# h6-miniprojekti - Perusylläpidon työkalut ja palomuuri (UFW) 

- __Tekijät:__ Ahti Aunola ja Miro Hirvikoski
- __Lisenssi:__ GNU General Public License v3.0

# __Kuvaus__

Tämän projektin ideana on automatisoida uuden Linux-palvelimen perusvalmistelu ja tietoturvan minimitaso yhdellä komennolla Ansiblen avulla.


# __Projektin Tarkoitus__

- Se asentaa UFW-palomuurin, avaa sinne SSH-portin 22 ja laittaa palomuurin päälle.
- Se asentaa myös ylläpidossa tarvittavat apuohjelmat kuten htop, curl ja treen.

# __Käyttöönotto__ 

Vaatii ansiblen ennen käyttöönottoa

- Kopioi git ja aja ``git clone https://github.com/SamaMies/h6-miniprojekti.git`` tai lataa ZIP-tiedosto ja pura se koneellesi
- Mene terminaaliin ja kansioon h6-miniprojekti-main/ansible
- Päivitä paketit komennolla ``sudo apt update`` ja aja komento ``ansible-playbook site.yml -K``. Kirjoita salasanasi pyydettäessä
 
# __Projektin rakenne__

<img width="1204" height="342" alt="image" src="https://github.com/user-attachments/assets/251bae6b-1c96-48b2-b798-7ba397d2fcbf" /> 

# __Koodi__

hosts.ini: Määrittää kohdekoneeksi localhost sekä paikallisen yhteyden ja Python-tulkin.
```
localhost ansible_connection=local

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```
ansible.cfg: Määrittää Ansiblen oletusasetukset, kuten oletuskohdelistan.
```
[defaults]
inventory = hosts.ini
```
site.yml: Määrittää playbookin pääajon, jossa tehtävät suoritetaan pääkäyttäjäoikeuksilla ja ajetaan ufw-rooli.
```
- hosts: all
  become: true
  roles:
    - ufw
```
main.yml: Asentaa tarvittavat paketit (htop, curl, tree, ufw) ja ottaa UFW-palomuurin käyttöön avaamalla TCP-portin 22.
```
- apt:
    name:
      - htop
      - curl
      - tree
      - ufw
    state: present
    update_cache: true

- ufw:
    rule: allow
    port: "22"
    proto: tcp

- ufw:
    state: enabled
```

# __Lopputulos__

Komennon ``ansible-playbook site.yml -K`` ajo (salasana tarvittaessa):

<img width="2376" height="822" alt="image" src="https://github.com/user-attachments/assets/7d042e5a-07b3-4ada-93d0-7545d1a01df3" />

Udelleenajo ja varmistus, että tila on idempotentti:

<img width="2905" height="813" alt="image" src="https://github.com/user-attachments/assets/710f660f-9731-4bf5-805e-b4ecd897c313" />
