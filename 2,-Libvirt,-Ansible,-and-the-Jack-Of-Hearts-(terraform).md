
>[!note] Motivasjonssitat
> _«All models are wrong, but some are useful»_ – George Box.


I Del 1 gikk vi gjennom en slags oppskrift på en installasjon av k8s "rett på jernet", der "jernet" er en (slags) type 2 hypervisor (qemu). Det involverte en masse nettverkskonfigurasjon og andre greier på host-maskinen (ubuntu 24.04 server) som vi nå tar bort igjen, idet vi tar en titt på libvirt. 

Jeg håper alle andre kom uskadet fra den forrige øvelsen, selv klarte jeg ikke replikere det jeg hadde gjort uten å endre ting flere ganger.

Målet denne gangen er ganske klart:
* Et *deklarativt* oppsett, så langt det er mulig. Jeg stoler ikke på meg selv nok til å kunne kjøre kommandoer i rett rekkefølge.
* Fordi det er deklarativt - Et Håp Om Gjenbruk™

Dette er forhåpentligvis sluttresultatet av denne litt virrete reisen i libvirrt:
![Hic Sunt Draconas (temp)](https://www.nystedt.no/assets/libvirt-abstraction.jpg)

Med andre ord - vi skal ikke forholde oss til *noe* på host-maskinen - bare **libvirt**.

Men skal vi få til det, så må vi først forholde oss til host-maskinen 
(fra nå sier jeg **`kringle`** istedenfor host-maskinen):
## [Hic sunt dracones](https://en.wikipedia.org/wiki/Here_be_dragons)
### Reset
>[!tip] Motivasjonssitat
>"Wax on, wax off" - Mr. Myagi


Hvis du ikke vil reinstallere serveren du jobber på - eller `kringle` om du vil , så må vi rydde litt opp.

Sett opp den opprinnelige konfigurasjonen i 01-netcfg.yaml (du tok vare på den, ikke sant?):
```
network:
  version: 2
  renderer: networkd
  ethernets:
    eno1:
      addresses:
        - 10.0.0.34/24
      routes:
        - to: default
          via: 10.0.0.1
      nameservers:
        addresses: [10.0.0.1,8.8.8.8]

```
   og  
   ```
systemctl stop tap-interfaces
systemctl disable tap-interfaces
systemctl status tap-interfaces

```

Nye ting (hvis du har reinstallert eller hoppet over den nokså ubrukelige del 1 - begynn her):

```
sudo apt update && sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager 
sudo usermod -aG libvirt,kvm $USER
sudo systemctl status libvirtd
newgrp libvirt
newgrp kvm
```

### Libvirt-oppsett 
Du kommer til å trenge en ny mappe med konfig (Det er mye konfig):

`take ~/yakshave` (take finnes i `zsh`/`oh-my-zsh`, men er det samme som `mkdir -p <dir> && cd <dir>` ellerno)

Ok. Vi trenger et nettverk for vm'ene (vi begynner med å slette default-nettet i tilfelle det finnes og har tatt hevd på `virbr0` allerede):

```bash
sudo virsh net-destroy default
sudo virsh net-undefine default
```
```
cat << EOF | tee yakshave-network.xml
<network>
  <name>yakshave</name>
  <bridge name='virbr0'/>
  <forward mode='nat'/>
  <ip address='10.0.2.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='10.0.2.10' end='10.0.2.254'/>
    </dhcp>
  </ip>
</network>
EOF
```

([HERE-documents i bash](https://www.howtogeek.com/719058/how-to-use-here-documents-in-bash-on-linux/)  er en fantastisk oppfinnelse, men jeg kan ikke gå alle skrittene for deg...)

[**libvirt** lager nettverks-interfacet](https://wiki.libvirt.org/VirtualNetworking.html) `virbr0`, 
og her setter vi opp et `yakshave`-nettverk, tilsvarende det som ble konfigurert i forrige post. DHCP betyr selvsagt at de virtuelle maskinene blir tildelt en (intern) ip-addresse av libvirt, som er greit nok i dette eksemplet.

etterfulgt av
`sudo virsh net-define yakshave-network.xml`

Start nettverket:
```
sudo virsh net-start yakshave 
sudo virsh net-autostart yakshave 
sudo virsh net-list --all # Should show "active"
```
Noen har laget verdens lengste cheat-sheet for virsh [her](https://computingforgeeks.com/virsh-commands-cheatsheet/). 
(19 A4-sider med utskrift, eller ca. 5.5 meter)
 
### VM-konfig - xml hell

libvirt styres av xml-filer, her er ekvivalenten til qemu-kommandolinjeparameterene for control/worker-nodene:

```xml
<!-- k8s-control.xml -->
<domain type='kvm'>  
  <name>k8s-control</name>
  <memory unit='GiB'>12</memory> <!-- la på litt her, siden jeg kan -->
  <vcpu>8</vcpu>
  <os>
    <type arch='x86_64'>hvm</type>
    <boot dev='hd'/>
  </os>
  <features>
    <acpi/><apic/>
  </features>
  <devices>
    <!-- Disk -->
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/images/noble-control.img'/>
      <target dev='vda' bus='virtio'/>
    </disk>

    <!-- Cloud-Init CDROM -->
    <disk type='file' device='cdrom'>
      <source file='/images/seed-control.img'/>
      <target dev='sdb' bus='sata'/>
      <readonly/>
    </disk>

    <!-- Network: Use libvirt's default NAT -->
    <interface type='network'>
      <source network='default'/>
      <model type='virtio'/>
    </interface>

    <!-- Console -->
    <serial type='pty'><target port='0'/></serial>
    <console type='pty'><target type='serial' port='0'/></console>
  </devices>
</domain>
```

```xml
<!-- k8s-worker-01.xml -->
<domain type='kvm'>
  <name>k8s-worker-01</name>
  <memory unit='GiB'>12</memory>
  <vcpu>8</vcpu>
  <os>
    <type arch='x86_64'>hvm</type>
    <boot dev='hd'/>
  </os>
  <features>
    <acpi/><apic/>
  </features>
  <devices>
    <!-- Disk -->
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/images/noble-worker.img'/>
      <target dev='vda' bus='virtio'/>
    </disk>

    <!-- Cloud-Init CDROM -->
    <disk type='file' device='cdrom'>
      <source file='/images/seed-worker.img'/>
      <target dev='sdb' bus='sata'/>
      <readonly/>
    </disk>

    <!-- Network: Use libvirt's default NAT -->
    <interface type='network'>
      <source network='default'/>
      <model type='virtio'/>
    </interface>

    <!-- Console -->
    <serial type='pty'><target port='0'/></serial>
    <console type='pty'><target type='serial' port='0'/></console>
  </devices>
</domain>
```

For de som har lest xml før så er dette grei skuring. Et `domain` i libvirt er en vm + konfigurasjon + alt rundt. 
Her brukes `kvm` som domain-type, som betyr at vi forhåpentligvis får hardware-akselerasjon på vm'ene. Libvirt støtter en rekke [hypervisors](https://libvirt.org/drivers.html), og vi kan (nesten) abstrahere bort hele det underliggende systemet.

Legg merke til at imagene er flyttet til /images og nå eies av libvirt-qemu:kvm 
(`chown libvirt-qemu:kvm /images && sudo chown libvirt-qemu:kvm /images/* && sudo chmod u+rwx /images -R`)

```
-rwx------  1 libvirt-qemu kvm  2444427264 Apr 30 09:37 noble-master.img
```
Imaget hentes fremdeles fra https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img

Nettverksoppsettet blir nå håndtert av virsh-magi, så du kan med fordel fjerne network-config fra seed.img vm'ene. 
 
```
sudo virsh define `pwd`/k8s-control.xml
sudo virsh define `pwd`/k8s-worker-01.xml
sudo virsh start  k8s-control 
sudo virsh start  k8s-worker-01 
```

for å finne ipaddressen til worker kan du bruke ` sudo virsh domifaddr k8s-worker-01`, som av en eller annen fjollete grunn ikke støtter json output så det hadde vært enkelt å automatisere en ssh-kommando, men du kan følge tipset:
>[!tips]
>Hvis du vil resolve vm-navnene for å kjøre `ssh k8s-control` så kan du installere `libnss-libvirt` og endre hosts-linjen på hosten i `/etc/nsswitch.conf` til 
>`hosts:          files libvirt libvirt_guest dns mymachines`. Da må du dog ta bort network-config fra seed.img til k8s-control, og stole på at ip-adressen ikke endrer seg (siden jeg tipper workernodene ikke liker at kontrollplanet flytter på seg). og installere nss-libvirt:
>`sudo apt install libnss-libvirt`

 *Provisjoneringen* av disse maskinene tar litt tid (noen minutter),  det samme gjør oppstarten av kontroll-planet, så du må vente en stund før du kan kjøre
 ```
 control: sudo k8s get-join-token k8s-worker-01 --worker
 worker:  sudo k8s join-cluster <token>
```

En manuell installasjon av k8s control-plan og worker-node tyder på at man faktisk ikke *trenger* 
den manuelle håndteringen av cilium 
(som AI forklarte langt og lenge var kjempenødvendig for at noe skulle virke i forrige del) - 
noe som gjør installasjonen av dette litt mindre knotete. 
Denne viser iallfall at alt ser bra ut i kube-system:
```
k logs daemonset/cilium -n kube-system --all-containers=true
```
(`k` er fremdeles et alias til `sudo k8s kubectl`)
Det er noen par tydelige fordeler med `libvirt`:
* Konfigurasjonen er mer `deklarativ` - vm'ene settes opp med xml-filer
* `virsh` starter og stopper nodene uten at man trenger konsoller kjørende i tmux ellerno - så alt er enklere å automatisere
* Nesten alt av nettverkskonfigurasjon blir gjort automatisk av `libvirt`, du trenger bare en linje i `/etc/nsswitch.conf` for å gjøre ting lettere å få tak i.

## Intermezzo
### Men, hva er egentlig [cilium](https://cilium.io/), som jeg maser om hele tiden?
Det fine med opensource-kode er at man enkelt kan kose seg med å lese koden og finne det ut.
Jeg laster ned koden: `gh repo clone cilium/cilium`  

| Language         | Files | Blank  | Comment | Code    |
| ---------------- | ----- | ------ | ------- | ------- |
| Go               | 17412 | 507778 | 707104  | 3692577 |
| HTML             | 612   | 19744  | 3242    | 382732  |
| YAML             | 1140  | 4110   | 5344    | 162047  |
| Text             | 572   | 7966   | 0       | 131332  |
| Markdown         | 754   | 20628  | 393     | 52349   |
| JSON             | 89    | 7      | 0       | 37983   |
| reStructuredText | 296   | 14944  | 19487   | 27396   |
| C/C++ Header     | 153   | 4889   | 9496    | 25003   |
| C                | 94    | 5723   | 3048    | 20187   |
| Assembly         | 65    | 2839   | 1506    | 13295   |
osv (det er flere språk og andre filformater  her. Du kan bruke[ `cloc .`](https://github.com/AlDanial/cloc?tab=readme-ov-file) for å lage denne oversikten selv).
Holy moly!  Det er 3.7 millioner linjer med go-kode, og 13k linjer med assembly, 131k med yaml! (Til sammenlikning er hele nettverksdelen i linux-kjernen i dag under 1 million linjer med C)

Hvis du søker gjennom kodebasen etter `TODO:` eller engelske obskøniteter så kan man ofte finne interessante detaljer. (1600+ todos, noen obskøniteter)

Jeg tror jeg velger å se igjennom denne koden litt senere[^1] - men det finnes en Documentation-mappe som inneholder [dette](https://docs.cilium.io/en/stable/)[^2][^3]. Den første delen sier bla.
> Cilium is open source software for transparently securing the network connectivity between application services deployed using Linux container management platforms like Docker and Kubernetes.

`iptables` på stereoider altså. I tillegg er det masse om metrics og sikkerhet, som vi sikkert kommer tilbake til.

Det er nok hygge for meg akkurat nå.


## Terraform av k8s

Ok. Nå slipper vi all manuell fikling med nettverk og tap-interfaces osv. I tillegg er det ganske enkelt å skripte opp noe som tar opp og ned de virtuelle maskinene. (se github repo)

Alt dette kan gjøres **enda** "enklere" - med en ny "abstraksjon" - terraform.
Terraform er en deklarativt[^4] konfigurasjonsstyringssystem, som heldigvis støtter libvirt.

(Jeg hadde et sitat om kart og terreng i forrige del, men tenkte egentlig ikke på at terraform faktisk lager terrenget fra kartet før akkurat nå. Alt henger sammen med alt, som Churchill ikke sa.

Før vi begynner med dette må en del ting på plass på `kringle`:
* nsswitch.conf - med endringene over, inkl installering av nss-libvirt
* mappen /var/lib/libvirt/images må opprettes, eid av libvirt_qemu:kvm
* apparmor-konfigen må endres så libvirt/virsh kan lese mappen over. For sikkerhets skyld. Har fått feil på dette, men ikke repeterbart. 
* libnss-libvirt og venner må installeres
* terraform må installeres

En fordel er at vi ikke trenger styre så mye med cloud-init - terraform gjør det meste for oss.

Men **nå** begynner jeg å bli kraftig lei av å konfigurere host-vm'en med **greier**[^5] manuelt for å få ting til å kjøre automatisk. Velkommen til **ansible**.

### Ansible
(Omtrent her har jeg reinstallert maskinen for å begynne på nytt. Du trenger ikke hvis du vil leve farlig. Jeg er fristet til å lage en cloudinit-cd av serveren nå)
Ansible er et provisjoneringssystem skrevet i `python`, så for å få ansible til å virke stabilt over tid [uten å få magesår](https://duckduckgo.com/?hps=1&q=python+environment+nightmare&atb=v343-1&ia=web) så må håndteringen av python-installasjonen *abstraheres* bort. Du kan selvsagt prøve uten, men vil sannsynligvis etter en stund, og etter en del inntak av nyco fruktsalt, forstå hvorfor dette var en god idé.

Nå har vi imidlertid lært noe, så nå vil vi ha *alt* så deklarativt som mulig.
>[!note]
>Men, hvorfor ikke `apt get install ansible`?
> Prøv! Kanskje alt virker etterpå, og om en uke - kanskje ikke. Derfor.

* Vi installerer [mise-en-place](https://mise.jdx.dev)

* Vi kjører `apt install pkgconfig libvirt-dev gcc python-3.12-dev`

> Flere av disse pakkene var ikke nødvendige sist gang jeg prøvde denne oppskriften. De av dere som forventer at datamaskiner er deterministiske burde være lettere overrasket nå. Uansett låste jeg pythonversjonen på 3.12.


vi lager denne `.mise.toml i en eller mappe`:
```toml
[tools]
python = "3.12" # eller ønsket versjon (men da må du surre med python-dev over)

[env]
_.python.venv = { path = ".venv", create = true, uv_create_args = ["--seed"] }

```
Etterfulgt av `mise use uv && mise install `
`source .venv/bin/activate` og `uv pip install ansible`.`
```bash

uvx --python 3.12 --from ansible-core ansible-galaxy collection install community.libvirt
uvx --python 3.12 --from ansible-core ansible-galaxy collection install community.general.snap
```

Du bør legge til en linje i /etc/sudoers så ansible ikke trenger passord for å kjøre sudo:
kjør `sudo visudo` og legg til
`brukernavn ALL=(ALL) NOPASSWD: ALL`

Ansible er altså ikke xml-hell, men holder til i en *YAML-dal*:

 ![yaml-dal, en U-dal med fraktur.U-daler er kjennetegnet ved en ganske jevn avrundet dalbunn, med bratte fjellsider opp til et fjellplatå på begge sider. Slike daler er dannet ved at en utløper fra en isbre - en brearm - har seget over terrenget over svært lang tid. Stein og sand fryser fast under breen, og når breen beveger på seg, virker steinene som et grovt sandpapir som «pusser» dalen i fasong.](https://www.nystedt.no/assets/yaml-dal.jpg)

<img src="https://www.nystedt.no/assets/yaml-dal.jpg" alt="placeholder" width="512">

`provision-host.yml`:
```- name: Configure KVM host for Terraform compatibility
  hosts: localhost
  become: yes
  vars:
    libvirt_dir: "/var/lib/libvirt/images"
    apparmor_profile: "/etc/apparmor.d/abstractions/libvirt-qemu"

  tasks:
    - name: Remove existing conflicting domains
      community.libvirt.virt:
        name: "{{ item }}"
        state: absent
      loop:
        - k8s-control
        - k8s-worker
      ignore_errors: yes

    - name: Ensure libvirt directory exists
      ansible.builtin.file:
        path: "{{ libvirt_dir }}"
        state: directory
        owner: root
        group: kvm
        mode: '0775'
        setype: virt_image_t

    - name: Set correct permissions for existing images
      ansible.builtin.file:
        path: "{{ libvirt_dir }}/*"
        owner: libvirt-qemu
        group: kvm
        mode: '0660'
      register: file_changes
      changed_when: file_changes.changed
      notify: Reload libvirt

    - name: Install libvirt NSS module
      ansible.builtin.apt:
        name: libnss-libvirt
        state: present
    
	- name: Install whois for mkpasswd
      ansible.builtin.apt:
        name: whois
        state: present    


    - name: Configure nsswitch.conf
      ansible.builtin.lineinfile:
        path: /etc/nsswitch.conf
        regexp: '^hosts:'
        line: 'hosts: files libvirt libvirt_guest dns'
        backrefs: yes

    - name: Update AppArmor policy
      ansible.builtin.lineinfile:
        path: "{{ apparmor_profile }}"
        line: "  \"{{ libvirt_dir }}/**\" rwk,"
        insertafter: '# image files'
        state: present
      notify: Reload AppArmor

    - name: Install Terraform
      block:
        - name: Update apt package index
          ansible.builtin.apt:
            update_cache: yes

        - name: Install prerequisites for Terraform
          ansible.builtin.apt:
            name:
              - gnupg
              - software-properties-common
            state: present

        - name: Add HashiCorp GPG key
          ansible.builtin.shell:
            cmd: |
              wget -O- https://apt.releases.hashicorp.com/gpg | gpg --dearmor | tee /usr/share/keyrings/hashicorp-archive-keyring.gpg
          args:
            creates: /usr/share/keyrings/hashicorp-archive-keyring.gpg

        - name: Verify HashiCorp GPG key fingerprint
          ansible.builtin.shell:
            cmd: |
              gpg --no-default-keyring --keyring /usr/share/keyrings/hashicorp-archive-keyring.gpg --fingerprint
          register: gpg_fingerprint
          changed_when: false

        - name: Add HashiCorp repository
          ansible.builtin.shell:
            cmd: |
              echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | tee /etc/apt/sources.list.d/hashicorp.list
          args:
            creates: /etc/apt/sources.list.d/hashicorp.list

        - name: Update apt package index after adding repository
          ansible.builtin.apt:
            update_cache: yes

        - name: Install Terraform
          ansible.builtin.apt:
            name: terraform
            state: present
      become: yes

  handlers:
    - name: Reload AppArmor
      ansible.builtin.service:
        name: apparmor
        state: reloaded

    - name: Reload libvirt
      ansible.builtin.service:
        name: libvirtd
        state: restarted

```
så skal det i prinsippet være bare å kjøre `ansible-playbook host-config.yml`.

Jeg er ikke helt sikker på om jeg liker det ansible gjør her oppe (jeg instruerte en LLM, men jeg nekter å gå av)   - vi har både regulære uttrykk, "cmd:"(som bare er et shellskript med kamo) og verb kamuflert som tilstand (`state:restarted`?), men det ser ut til å gjøre det den skal. Det vil si - jeg installerte da bare terraform via snap -  og burde ikke trenge å hente ned gpg-greier og legge til hashicorp som et apt repository. Vi prøver en gang til 
(Dette var for å lære deg å ikke blindt copy-paste ting fra tilfeldige nettsider):

provision-host.yml - den jeg faktisk tror på:
```
---
- name: Provision Host Machine
  hosts: localhost
  gather_facts: true
  become: yes
  vars:
    local_image_dir: "/images"
    libvirt_dir: "/var/lib/libvirt/images"
    apparmor_profile: "/etc/apparmor.d/abstractions/libvirt-qemu"

  tasks:
    - name: Install qemu
      ansible.builtin.apt:
        name:
          - qemu-kvm
          - libvirt-daemon-system
          - libvirt-clients
          - virt-manager
          - cloud-image-utils
          - libnss-libvirt
       state: present

    - name: Install Terraform
      block:
        - name: Install Terraform
          ansible.builtin.snap:
            name: terraform
            state: present
            classic: true
      become: yes

    - name: Add current user to libvirt and kvm groups
      become: true
      ansible.builtin.user:
        name: "{{ ansible_user_id }}"
        groups: libvirt,kvm
        append: yes

    - name: Remove existing conflicting domains
      community.libvirt.virt:
        name: "{{ item }}"
        command: undefine
      loop:
        - k8s-control
        - k8s-worker
      ignore_errors: yes

    - name: Ensure yakshave image directory exists
      ansible.builtin.file:
        path: "{{ local_image_dir }}"
        state: directory
        owner: libvirt-qemu
        group: kvm
        mode: '0775'
        setype: virt_image_t

    - name: Ensure libvirt directory exists
      ansible.builtin.file:
        path: "{{ libvirt_dir }}"
        state: directory
        owner: root
        group: kvm
        mode: '0775'
        setype: virt_image_t

    - name: Configure nsswitch.conf
      ansible.builtin.lineinfile:
        path: /etc/nsswitch.conf
        regexp: '^hosts:'
        line: 'hosts: files libvirt libvirt_guest dns'
        backrefs: yes

    - name: Ensure the libvirt-qemu.d directory exists
      file:
        path: /etc/apparmor.d/abstractions/libvirt-qemu.d
        state: directory
        mode: '0755'

    - name: Add custom AppArmor rules for libvirt storage
      copy:
        dest: /etc/apparmor.d/abstractions/libvirt-qemu.d/99-custom-storage
        content: |
          # Custom libvirt storage paths
          /images/** rwlk,
          /var/lib/libvirt/yakshave_pool/** rwlk,
      notify:
        - Reload AppArmor

    - name: Warn user to re-login for group changes to take effect
      ansible.builtin.debug:
        msg: "You must log out and log back in (or reboot) for new group memberships to apply."

  handlers:
    - name: Reload AppArmor
      ansible.builtin.service:
        name: apparmor
        state: reloaded

    - name: Reload libvirt
      ansible.builtin.service:
        name: libvirtd
        state: restarted

```
>
>Teksteditorer og AI vil legge inn tabulator-tegn istedenfor mellomrom og ødelegge hele konfigen hver gang du ikke følger med.  Med for eksempel `vim` kan du bruke `:set list` for å se om du har mellomrom eller tabulator. Husk at yaml er "human readable", men ikke "human writable". For 20 år siden var `perl` sett på som et programmeringsspråk som var "write-only". YAML i dag er "read-only".
>I tillegg til `:set list` så kan en fysisk linjal eller snekkervinkel også være nyttig...

### Terraform
Det viser seg at terraform kan provisjonere alt av virtuelle maskiner og moro med én fil[^6] - inklusive cloud-init-oppsettet. Hadde den bare kunnet hente ned seg selv, så hadde jeg sluppet ansible i forrige avsnitt.

Terraform har selvsagt definert sitt eget [filformat](https://developer.hashicorp.com/terraform/language), for hverken `yaml`, `toml`, `json`,eller `xml` (eller `hocon`, eller `ini`) er  bra nok for Hashicorp. Om ikke annet så kan terraform-filer autoformatteres med `terraform fmt`, og bryr seg ikke om noen lurer inn en tabulator isteden for fire innrykk i tekstfilen.

Etter ansible-oppsettet i forrige kapittel så har vi et grunnlag for å sette opp ting på en saklig (les deklarativ) måte med terraform:
```
# main.tf
terraform {
  required_providers {
    libvirt = {
      source = "dmacvicar/libvirt"
      version = "0.8.3"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}
resource "libvirt_network" "k8s_network" {
  name      = "default"
  mode      = "nat"
  autostart = true
  addresses = ["10.0.2.0/24"]
  dhcp {
    enabled = true
  }
}

# Base OS image (Ubuntu 24.04)
resource "libvirt_volume" "base_image" {
  name   = "noble-base.img"
  source = "/images/noble.img"
  format = "qcow2"
#  source = "https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img"
}

resource "libvirt_volume" "control_disk" {
  name           = "k8s-control.qcow2"
  base_volume_id = libvirt_volume.base_image.id
  format         = "qcow2"
}

resource "libvirt_volume" "worker_disk" {
  name           = "k8s-worker.qcow2"
  base_volume_id = libvirt_volume.base_image.id
  format         = "qcow2"
}


# Cloud-init configuration for control plane
resource "libvirt_cloudinit_disk" "control_init" {
  name           = "control-init.iso"
  user_data      = data.template_file.control_user_data.rendered
  #network_config = data.template_file.network_config.rendered
}

# Cloud-init configuration for worker
resource "libvirt_cloudinit_disk" "worker_init" {
  name           = "worker-init.iso"
  user_data      = data.template_file.worker_user_data.rendered
  #network_config = data.template_file.network_config.rendered
}

# Control plane user data
data "template_file" "control_user_data" {
  template = <<-EOT
  #cloud-config
  hostname: ${var.control_host}
  fqdn: ${var.control_host}.k8s.local
  manage_etc_hosts: true
  users:
    - name: kubeadmin
      groups: sudo
      shell: /bin/bash
      sudo: ALL=(ALL) NOPASSWD:ALL
      lock_passwd: false
      ssh_authorized_keys:
        - ${file("/home/jarin/.ssh/id_ed25519.pub")}
  package_update: true
  packages:
    - jq
    - yq
    - snapd
  runcmd:
    - snap install k8s --classic --channel=1.32-classic/stable
    - k8s bootstrap
    - ufw allow 22/tcp
    - ufw allow 6443/tcp
    - ufw allow 6400/tcp
    - ufw allow 2379:2380/tcp
    - ufw allow 10250/tcp
    - ufw allow 10259/tcp
    - ufw allow 10257/tcp
    - ufw --force enable
  final_message: "Control plane setup complete"
  EOT
}

# Worker node user data
data "template_file" "worker_user_data" {
  template = <<-EOT
  #cloud-config
  hostname: ${var.worker_host}
  fqdn: ${var.worker_host}.k8s.local
  manage_etc_hosts: true
  users:
    - name: kubeadmin
      groups: sudo
      shell: /bin/bash
      sudo: ALL=(ALL) NOPASSWD:ALL
      lock_passwd: false
      ssh_authorized_keys:
        - ${file("/home/jarin/.ssh/id_ed25519.pub")}
  ssh_pwauth: true
  package_update: true
  packages:
    - jq
    - yq
    - snapd
  runcmd:
    - echo "console" >> /etc/securetty
    - echo "ttyS0" >> /etc/securetty
    - snap install k8s --classic --channel=1.32-classic/stable
    - ufw allow 10250/tcp
    - ufw allow 22/tcp
    - ufw allow 30000:32767/tcp
    - ufw --force enable
  final_message: "Worker node setup complete"
  EOT
}

# Control plane VM
resource "libvirt_domain" "control_plane" {
  name   = var.control_plane
  memory = "8192"
  vcpu   = 4


  cloudinit = libvirt_cloudinit_disk.control_init.id

  disk {
    volume_id = libvirt_volume.control_disk.id
  }

  network_interface {
    network_name = libvirt_network.k8s_network.name
    hostname = "k8s-control"
    wait_for_lease = true
  }

  console {
    target_port = "0"  
    type = "pty"
    target_type = "serial"
  }
  timeouts {
    create = "15m"
  }
  depends_on= [libvirt_cloudinit_disk.control_init]

 }

# Worker node VM
resource "libvirt_domain" "worker1" {
  name   = var.worker1
  memory = "4096"
  vcpu   = 4

  cloudinit = libvirt_cloudinit_disk.worker_init.id

  disk {
    volume_id = libvirt_volume.worker_disk.id
  }

  network_interface {
    network_name = libvirt_network.k8s_network.name
    wait_for_lease = true
  }

  console {
    target_port = "0"  
    type = "pty"
    target_type = "serial"
  }
}

# Variables
variable "control_host" {
  default = "k8s-control"
}

variable "worker_host" {
  default = "k8s-worker-01"
}
```
(Portene som åpnes her er en oppsummering fra en LLM, men dokumentasjonen [sier noe annet.](https://kubernetes.io/docs/reference/networking/ports-and-protocols/) . Kommer sikkert til å bli et problem senere)
 
Normalt splitter man opp .tf-filene i variables.tf, control.tf osv - men oppsettet er såpass enkelt at jeg foreløpig la alt inn her. Du kan se på oppsettet på github-repoet (som sikkert har noen bugfikser også) .
```
 terraform apply --auto-approve
```
i mappen med `main.tf` for å starte og tilsvarende
 ```
terraform destroy --auto-approve
```
når vi vil ta ned systemet.
>[!note] Tips
>Du kan legge inn disse kommandoene i `mise.toml`-fila og slippe å skrive 30 tegn hver gang du skal gjøre noe. Eller lage et godt gammeldags bash/zsh-alias, hvis du nekter å følge med i tiden.

Funket det?

Neida. I utgangspunktet feilet det på grunn av dette: https://github.com/dmacvicar/terraform-provider-libvirt/issues/546 , men jeg dro i en tidsmaskin en time tilbake i tid og fikset ansible-fila, så det funket muligens for deg.

Det er også fristende å automatisere det get-join-token/join-cluster-greiene, men foreløpig kan det også gjøres manuelt, syns jeg:
 ```
 control: sudo k8s get-join-token k8s-worker-01 --worker
 worker:  sudo k8s join-cluster <token>
```
Merkelig nok trengs altså ikke containerd-konfigurasjonsfila på worker, pinning av kjerner eller det cilium-greiene fra forrige del lenger. 
Jeg kunne prøvd å finne ut hva som foregår, men det *virker* med *mindre* konfigurasjon, så jeg har ikke lyst til å jinxe noe nå. Det er uansett litt mistenkelig, for det pleier ikke være mulig å abstrahere seg bort fra problemer på den måten.

## WTF?
Poenget her er altså at konfigurasjonen nå har blitt (mer) **deklarativ**. Vi er mer interessert i hva tilstanden skal være enn hva som skal til for få tilstanden til å bli det vi ønsker. Det likner egentlig litt på noen av prinsippene rundt [funksjonell programmering og immutable data](https://www.theserverside.com/tip/Understanding-the-principles-of-functional-programming). Bare litt - det er tross alt også en slags modell. 

Det er fremdeles litt irriterende at det er litt fikling som må til for å få dette deklarativt. Men skal alt automatiseres her så må jeg lage en cloud-init for `kringle` også, noe som ikke skjer før jeg blir skikkelig gretten.
# Kubernetes!
Nå er det på tide å **bruke** det vi har lagd. Først trenger vi konfigen fra kubernetes-clusteret

Fra hosten:
`ssh k8s-control sudo k8s config > yakshave-cluster`
prøv med `kubectl --kubeconfig=yakshave-cluster get pods -n kube-system`
Du skal da ha kontakt med clusteret fra hosten.
Hvis du plasserer [yakshave](https://en.wiktionary.org/wiki/yak_shaving)-cluster i .kube/config , så blir den brukt automatisk (og du slipper å spesifisere `--kubeconfig`.
En **enda bedre** løsning er å bruke `mise` i mappen med konfigurasjon, da legger du inn
```toml
[env]
KUBECONFIG="/home/username/mappe/yakshave-cluster"
```
i `mise.toml`. Da peker environment på rett cluster så lenge du er i config-mappen.
## Deploye en app
Mer konfigurasjon - du trenger et privat docker registry (Jeg burde lagt dette inn i ansible-planen, men det kan du gjøre selv som en øvelse):
```
sudo addgroup --system docker
sudo apt get install docker-registry
sudo snap install docker
sudo adduser $USER docker
newgrp docker
sudo snap disable docker  # kanskje ikke nødvendig, men heller ikke farlig
sudo snap enable docker   # samme her

```
For at registry skal bli tilgjengelig fra clusteret så må vi enten slå på https eller slå av sikkerhet. Uansett må vi fikle litt (og det er litt styr å få SSL-sertifikater på et privat nett) - så jeg prøver meg på det antatt enkleste - ingen sikkerhet.
Heldigvis har vi nå terraform, så vi kan legge inn dette:
```
resource "libvirt_domain" "k8s_node" {
  # ... (dine vanlige innstillinger)
  user_data = <<-EOF
              #cloud-config
              write_files:
                - path: /etc/containerd/certs.d/10.0.0.34:5000/hosts.toml
                  permissions: '0644'
                  content: |
                    server = "http://10.0.0.34:5000"
                    [host."http://10.0.0.34:5000"]
                      capabilities = ["pull", "resolve"]
                      skip_verify = true
              runcmd:
                - systemctl restart containerd
              EOF
}

```
en `terraform destroy/apply` gjør susen.



>[!note] Tips
> Dersom du bruker AI som støttehjul, så vær klar over at ikke alle LLM'er kjenner til særegenhetene til ubuntu og k8s-snap-versjonen. Den har et litt annen oppsett enn den vanlige kubernetes-installasjonen, og jeg angrer på at jeg ikke installerte standard kubernetes omtrent på dette punktet.
>
### En App
Den enkleste måten å lage en jvm-basert app, stappe den inn i en docker-container og deploye den i en pod er kanskje med `scala` (en nyere 3.x-versjon):
```
cat << EOF >> mise.toml 
[tools] 
java = "17" 
scala = "3.6.4" 
[tasks.build-docker] 
description = "Builds the Scala app into a Docker image" run = "scala-cli --power package . --docker --docker-image-repository hello-scala --docker-image-tag latest" 
EOF

```

```
cat << EOF > Hello.scala
//> using scala "3.6.4"
//> using lib "org.http4s::http4s-ember-server:0.23.30"
//> using lib "org.http4s::http4s-dsl:0.23.30"

import cats.effect.*
import org.http4s.*
import org.http4s.dsl.io.*
import org.http4s.ember.server.EmberServerBuilder
import com.comcast.ip4s.*

object DockerApp extends IOApp:
  def run(args: List[String]): IO[ExitCode] =
    EmberServerBuilder
      .default[IO]
      .withHost(host"0.0.0.0")     
      .withPort(port"8080")
      .withHttpApp(
        HttpRoutes.of[IO] { case GET -> Root =>
          Ok("Hello World")
        }.orNotFound
      )
      .build
      .use(_ => IO.never)
      .as(ExitCode.Success)
EOF
```
`mise use scala-cli`

Bygg den opp med `mise build-docker`

>[!note]
>Slå den du, maven pom.xml-filer og Spring Boot!

Vi pusher den til vårt nye docker-repository:
```
docker tag hello-scala:latest 10.0.0.34:5000/hello-scala:latest
docker push 10.0.0.34:5000/hello-scala:latest
```
Lager en magisk kubernetes yaml-fil (en konfigurasjon)
hello.yml:
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-scala-app
  namespace: default
  labels:
    app: hello-scala
spec:
  replicas: 5
  selector:
    matchLabels:
      app: hello-scala
  template:
    metadata:
      labels:
        app: hello-scala
    spec:
      containers:
        - name: hello-scala
          image: hello-scala:latest
          ports:
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: hello-scala-service
  namespace: default
spec:
  selector:
    app: hello-scala
  ports:
    - protocol: TCP
      port: 8080
      targetPort: 8080
      nodePort: 30081
  type: NodePort

```
 Vi skalerer for fremtiden, og hiver opp 5 replicas/pod'er. Det er jo tross alt hele poenget med kubernetes: [Web scale](https://www.youtube.com/watch?v=b2F-DItXtZs) (meme-alert)

`k apply -f hello.yml`
`k get pods`

Det funket jo ikke.

Problemet er at vi har et privat docker repository, og perplexity skjønner *virkelig* ikke hvorfor  - eller at jeg bruker canonical kubernetes-installasjonen via snap, og gir velmenende forslag om alt mulig annet. Vi trenger (på hver node) følgende:
`sudo mkdir -p '/etc/containerd/hosts.d/10.0.0.34:5000'`
```
 cat << EOF | sudo tee /etc/containerd/hosts.d/10.0.0.34:5000/hosts.toml
 [host."http://10.0.0.34:5000"]
capabilities = ["pull", "resolve"]
EOF
 ```
`sudo systemctl restart snap.k8s.containerd.service`

Nå så nær slutten av denne teksten har jeg ikke lyst til å endre terraform-filen over og få dette inn i teksten - men det ligger forhåpentligvis i github-repoet.
 
```
> k get pods -n default -o wide
NAME                               READY   STATUS             RESTARTS   AGE     IP           NODE            NOMINATED NODE   READINESS GATES
hello-scala-app-54bdd8c986-bw62s   1/1     Running            0          3m40s   10.1.0.206   k8s-control     <none>           <none>
hello-scala-app-54bdd8c986-jwtr2   1/1     Running            0          3m40s   10.1.1.184   k8s-worker-01   <none>           <none>
hello-scala-app-54bdd8c986-lwnsg   1/1     Running            0          3m40s   10.1.0.52    k8s-control     <none>           <none>
hello-scala-app-54bdd8c986-qtnp9   0/1     ImagePullBackOff   0          3m40s   10.1.1.238   k8s-worker-01   <none>           <none>
hello-scala-app-54bdd8c986-ssddp   1/1     Running            0          3m40s   10.1.1.131   k8s-worker-01   <none>           <none>
```
Web scale!
En av podene har ImagePullBackOff,som betyr at den har en dårlig dag, og da kverker vi den bare, for nå begynner det å holde. 
(Problemet var egentlig at jeg jugde i stad og glemte å fikse container-greiene rett over på worker-noden. Det er nettopp derfor man lager terraform-filer istedenfor å prøve å huske å gjøre ting overalt)

`k delete pod hello-scala-app-54bdd8c986-qtnp9`

Siden jeg har bedt om 5 replikas , så vil den sørge for at det er 5 podder, så den fyrer opp en ny av seg selv. Endrer jeg til 500, så vil den gladelig fyre opp så mange. 
 
Appen er tilgjengelig på k8s-control:
curl http://localhost:30081/
funker. 
Men på `kringle` fungerer ikke `curl http://k8s-control:30081` ??
... 
Jeg siterer meg selv tidligere:
> (Portene som åpnes her er en oppsummering fra en LLM, men dokumentasjonen [sier noe annet.](https://kubernetes.io/docs/reference/networking/ports-and-protocols/) . Kommer sikkert til å bli et problem senere)

Hvis jeg spør min nå veldig forvirrede LLM (Jeg har nå konteksten full med k8s-kommandoer, jevnlig gjentatt at jeg kjører k8s-classic `snap`-installasjonen i ubuntu, (versjon 1.32), noe den altså glemmer etter to spørsmål, og jeg forer den alt om nettverk og config, og den mansplainer ting som:
```## Step 1: Set Up NAT Port Forwarding on Host (Reiterated)

With libvirt’s NAT mode (`forward mode='nat'`), inbound traffic from the host to the VM on port `30081` requires explicit forwarding (search result 3 indirectly supports this via `iptables` rules for routing):

- Add NAT rules on the host machine:
    
    bash
    
    `sudo iptables -t nat -A PREROUTING -p tcp --dport 30081 -j DNAT --to-destination 10.0.2.152:30081 sudo iptables -t nat -A POSTROUTING -p tcp -d 10.0.2.152 --dport 30081 -j MASQUERADE`
    
- Optionally for `k8s-worker-01`:
    
    bash
    
    `sudo iptables -t nat -A PREROUTING -p tcp --dport 30081 -j DNAT --to-destination 10.0.2.248:30081 sudo iptables -t nat -A POSTROUTING -p tcp -d 10.0.2.248 --dport 30081 -j MASQUERADE`
    
- Save the rules:
    
    bash
    
    `sudo apt-get install iptables-persistent sudo iptables-save > /etc/iptables/rules.v4`
    

## Step 2: Ensure Firewall Allows Traffic on Host

Ensure no firewall rules block traffic to port `30081` (your `nftables` output managed by `iptables-nft` didn’t show explicit blocks, but let’s add allow rules):

- Add explicit allow rules:
    
    bash
    
    `sudo iptables -A INPUT -p tcp --dport 30081 -j ACCEPT sudo iptables -A FORWARD -p tcp -d 10.0.2.152 --dport 30081 -j ACCEPT sudo iptables -A FORWARD -p tcp -d 10.0.2.248 --dport 30081 -j ACCEPT sudo iptables-save > /etc/iptables/rules.v4`
## Step 2: Ensure Firewall Allows Traffic on Host

Ensure no firewall rules block traffic to port `30081` (your `nftables` output managed by `iptables-nft` didn’t show explicit blocks, but let’s add allow rules):

- Add explicit allow rules:
    
    bash
    
    `sudo iptables -A INPUT -p tcp --dport 30081 -j ACCEPT sudo iptables -A FORWARD -p tcp -d 10.0.2.152 --dport 30081 -j ACCEPT sudo iptables -A FORWARD -p tcp -d 10.0.2.248 --dport 30081 -j ACCEPT sudo iptables-save > /etc/iptables/rules.v4`
```

Agh, dette er jo bare tull, og en voldsom mengde ikke-deklarativt oppsett jeg nekter å gjøre bare for å sjekke om den har rett.
Så jeg prøvde heller `sudo ufw disable` på nodene. 

```
curl 10.0.2.152:30081
Hello World%
```
>[!note] Achievement unlocked
> 
> Hello world på k8s

### Et lite etterspill
Hvis du faktisk ber om 500 replikas, så kan det ta litt tid før du får kontakt med clusteret ditt igjen[^9]. 
![[https://www.nystedt.no/assets/not-web-scale.jpg]]
Jeg fikk faktisk aldri kontakt med clusteret med kubectl igjen, selv etter en restart. Maskinen min er visst ikke helt webscale allikevel.
Etter noen timer kom jeg inn på konsollet: 
```
 kubeadmin@k8s-control:~$ uptime
 15:34:01 up  1:12,  1 user,  load average: 973.02, 1016.53, 1073.93
 ```
Hvis du prøver akkurat dette selv så er en mulig fiks (uten en restart/terraform destroy etc.) å kjøre `sudo killall java` på kontrollplanet, og deploye en gang til med noen hundre færre replikas. Det finnes sikkert mer elegante måter å stoppe dette på, eller stoppe utviklere fra å spise opp hele cloud-budsjettet på en time bare fordi de har fått et anfall av FAFO. Jeg brøt forøvrig noen kapasitetsregler for k8s: https://kubernetes.io/docs/setup/best-practices/cluster-large/


>[!note] En liten advarsel
> Husk at LLM'er skraper hele internett for tekst og samler 10 års akkumulert kunnskap og  samt utallige versjoner av kubernetes, libvirt og ubuntu fra StackOverflow, reddit, og tekster som dette, og gulper ut en oppsummering som en slags plausibel forklaring på alle dine problemer basert på, vel , statistikk. Hvis du blindt copy-paster det den gir deg så kan du få en nokså "barokk" kubernetes/libvirt-config. Selv om oppsettet ditt er deklarativt trenger det ikke være bra.




### Github
Github repo: 
### Opp av kaninhullet
> *Vil du tjene masse penger kjapt og bli en lokal cloud provider med libvirt?*
> Lykke til. Men finn en serviett og regn litt på det før du kjøper inn hardware. Ikke ring meg. Med mindre du er desperat, og fra et møblert hjem.


 Vi har igjen  eksempler på at  abstraksjoner (terraform/ansible) ikke helt kan deklarativt definere det vi ønsker, uten å fikle litt .  Det samme gjelder kubernetes - hvis de underliggende systemene (f.eks containerd) ikke vet nok om systemet under  blir ting vondt og vanskelig.
 Det man kanskje legger merke til at at konfigurasjonen (og *knotet*) blir litt enklere - og  mer deklarativt -  etterhvert som man beveger seg utover i denne abstraksjonsløken. 
 Den delen som skal til for å bootstrappe automatiseringen er også mye mindre.
 I tillegg er det fremdeles mulig å skyte seg selv i foten med denne riggen. Både foten og våpenet har blitt mye større.
 
 Vi har iallfall fått til:

 * Bort med manuell oppstart av vm'er og oppsett av nettverk (nesten)
 * Deklarativ provisjonering av vm'er med først `libvirt`, så `terraform`.
 * Deklarativ provisjonering av `kringle` med `ansible`
 * Et oppsett av docker-registry, kubernetes(containerd), mangel på TLS og brannvegger som vil få sikkerhetseksperten til å ta frem shuriken-settet sitt[^8], men som er Godt Nok™ for demoformål.
 * En sunn skepsis til hva LLM'er faktisk foreslår. (Hvorfor er de så **verbose**? Hvorfor vil de alltid vise de 5-10 neste stegene på en vegg av tekst, når steg 1 nesten alltid er feil eller på feil premiss? Og hvordan kan  de miste konteksten mellom to spørsmål, men begynner å bable om terraform igjen lenge etterpå?)

Hva mangler?
* Sikkerhet. Sertifikathåndtering, kryptering, brukertilgang, sikring av repository. You name it. We don't have it. Det blir mye mer av dette i neste del, med skygreier.
* Det hadde kanskje vært lurt å gjøre det vanskeligere å kjøre clusteret i senk.
* En pipeline for å sette opp miljøer i ekte "Infrastructure as Code"-stil.
* Fremdeles må ting gjøres manuelt. Det er fristende lage en full cloud-init/ansible-konfig for `kringle`.
* Man kan si mye om `journalctl -f`  - men saklig logging/observability er det ikke.
* Dette er fremdeles en løsning med "single point of failure." (Målet er altså no points of failure, ikke multiple - selv om det er et vanlig problem i microservice-land.)
* Det hadde vært kjekt med et fornuftig DNS-oppsett. Og et fornuftig opplegg for å sette opp trafikk/tilgang utenfra. Dette blir litt viktig i skyen.
* postgres-operator. Husker du postgres-operator? Det var det denne serien **egentlig** handlet om. Mens jeg knoter sammen neste del så kan du ta en lytt på [Alice's Restaurant](https://youtu.be/m57gzA2JCcM).

## Var det noe poeng med dette her?
```
  
Are any major cloud providers actually using libvirt as a subsystem? Is it at all feasible? I see for example hetzner is using qemu-ga on the instances, that tells me some actually use these open source technologies in some sense.

Answer
Flere store skyleverandører bruker **libvirt** som en del av sin infrastruktur, spesielt i kombinasjon med KVM/QEMU. Her er en oppsummering:

## **Libvirts rolle i skymiljøer**

blablaBLABLA
        
2. **Bruk i OpenStack og KubeVirt**
    
    - **OpenStack** bruker libvirt som standard for KVM-hosting[4](https://platform9.com/blog/understanding-kvms-role-in-modern-cloud-environments/)[9](https://www.techtarget.com/searchitoperations/tip/Cloud-Linux-vendors-cash-in-on-KVM-based-virtualization).
        
    - **KubeVirt** (Kubernetes-basert VM-styring) integrerer med libvirt for hybrid container/VM-miljøer[4](https://platform9.com/blog/understanding-kvms-role-in-modern-cloud-environments/).
        
3. **Eksempler på leverandører**
    
    - **IBM Cloud** og **oVirt**: Bruker libvirt som kjernekomponent[7](https://www.ovirt.org/)[9](https://www.techtarget.com/searchitoperations/tip/Cloud-Linux-vendors-cash-in-on-KVM-based-virtualization).
        
    - **AWS EC2**: Noen instanstyper (f.eks. C5/M5) kjører på KVM blabla  
        

## **Feasibility og utfordringer**
blablabla

## **Konklusjon**

Libvirt er **bredt brukt i open source-baserte skyplattformer** (OpenStack, Proxmox, oVirt) og mindre leverandører som Hetzner. Store kommersielle leverandører (AWS, Google) bruker ofte modifiserte varianter, men KVM/libvirt er en kritisk del av infrastrukturen der QEMU er involvert.

```
https://kubevirt.io/ nevnt over ser forøvrig litt interessant ut. Samme med https://www.ovirt.org 


Er vi nå ferdige med alle abstraksjonene og lagene med kompleks konfigurasjon som blir laget for å slippe kompleks konfigurasjon? Jepp! Det var alt!





Bare tulla.

[YAKSHAVE-LIBVIRT](https://github.com/jarin/yakshave-libvirt)


### Fotnoter (ish)
[^1]: Det vil si: aldri (men koden jeg lastet ned i 2015 med samme formål ligger der fremdeles, i "skammens mappe", som jeg kaller `$HOME/src`)

[^2]: Hvordan klarer de egentlig å holde orden på dette uten å bruke Confluence?

[^3]: Fotnoten over er en vits. (Dessverre er det ikke mulig å lage fotfotnoter.) Jeg er veldig for prinsippet med å la dokumentasjonen følge kodebasen, men av en eller annen merkelig grunn så velger man i de aller fleste prosjekter å dokumentere alt et helt annet sted, gjerne flere ganger, sannsynligvis siden det er mer tilfredsstillende å lage struktur som alle andre må følge, enn å faktisk fylle ut strukturen som andre har laget, med innhold. Tilsvarende fenomener finner vi i programvareutvikling, så det kan jo hende at det her faktisk var *gøy* å skrive disse 3.6 millioner linjene med Go, men jeg tillater meg å tvile litt.

[^4]: Som altså betyr at du hevder noe i konfigurasjonsfiler, så er det opp til terraform å få påstanden din til å bli rett. Dette er i motsetning til å lage en haug av shell-skripts som kjører kommandoer for å endre på ting. Hvis du har lagd noen tusen shell-scripts i din tid så vil du sette pris på denne abstraksjonen.

[^5]: Altså en blanding av endring av tekstfiler og shell-skripts som gjør ting.

[^6]: Dette kalles en "teralith". En veldig liten en, i dette tilfellet. Men som alt annet vil slike filer vokse, så jeg lover å brekke teralitten opp i fornuftige komponenter senere (sannsynligvis blir det splittet alt i githubrepoet). Jeg ville egentlig på norsk kalt det et konglomerat - etter bergarten.
[^8]: Hvis noen har slike ting liggende, så er det SecOps-folket.
	

[^9]: Et cluster med 500 pod'er er det cloud-leverandørene kaller en *pengemaskin*
