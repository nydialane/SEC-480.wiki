```
- name: Create AD Users and Groups
  hosts: dc-blue1
  gather_facts: no

  vars_files:
    - vault.yml

  vars:
    csv_file: users.csv
    accounts_ou: "OU=accounts,DC=BLUE1.local,DC=local"
    groups_ou: "OU=groups,OU=accounts,DC=BLUE1.local,DC=local"
    password_log: "./output/passwords.csv"

  tasks:
    - name: Ensure output dir exists
      delegate_to: localhost
      ansible.builtin.file:
        path: /ansible/output
        state: directory
        mode: "0700"

    - name: Read CSV
      ansible.builtin.read_csv:
        path: "{{ csv_file }}"
      register: users_data
      delegate_to: localhost

    - name: Extract unique groups
      ansible.builtin.set_fact:
        unique_groups: "{{ users_data.list | map(attribute='group') | unique | list }}"

    - name: Create AD groups
      microsoft.ad.group:
        name: "{{ item }}"
        path: "{{ groups_ou }}"
        scope: global
        category: security
        state: present
      loop: "{{ unique_groups }}"
      vars:
        ansible_user: "{{ ad_user }}"
        ansible_password: "{{ ad_password }}"
        ansible_connection: winrm

    - name: Create users
      vars:
        pw: "{{ lookup('ansible.builtin.password', '/ansible/output/' ~ user.username ~ '.pwd length=16 chars=ascii_letters,digits,_.-') }}"
      loop: "{{ users_data.list }}"
      loop_control:
        loop_var: user
      block:
        - name: Create AD user
          microsoft.ad.user:
            name: "{{ user.username }}"
            password: "{{ pw }}"
            path: "{{ accounts_ou }}"
            groups:
              - "{{ user.group }}"
            enabled: true
            update_password: on_create
            state: present
          vars:
            ansible_user: "{{ ad_user }}"
            ansible_password: "{{ ad_password }}"
            ansible_connection: winrm

        - name: Save password for testing only
          delegate_to: localhost
          ansible.builtin.lineinfile:
            path: "{{ password_log }}"
            create: yes
            line: "{{ user.username }},{{ pw }}"
            mode: "0600"
```


```
user_id,username,group,breed
1,user1,cats,Siamese
2,user2,cats,Persian
3,user3,cats,Maine Coon
4,user4,cats,Bengal
5,user5,cats,Sphynx
6,user6,cats,Ragdoll
7,user7,cats,British Shorthair
8,user8,cats,Abyssinian
9,user9,cats,Scottish Fold
10,user10,cats,American Shorthair
11,user11,cats,Siberian
12,user12,cats,Norwegian Forest
13,user13,cats,Devon Rex
14,user14,cats,Cornish Rex
15,user15,cats,Burmese
16,user16,cats,Tonkinese
17,user17,cats,Balinese
18,user18,cats,Oriental Shorthair
19,user19,cats,Turkish Angora
20,user20,cats,Turkish Van
21,user21,cats,Chartreux
22,user22,cats,Manx
23,user23,cats,Ocicat
24,user24,cats,Selkirk Rex
25,user25,cats,LaPerm
26,user26,cats,Exotic Shorthair
27,user27,cats,Somali
28,user28,cats,Bombay
29,user29,cats,Himalayan
30,user30,cats,Russian Blue
31,user31,cats,Singapura
32,user32,cats,Chausie
33,user33,cats,Peterbald
34,user34,cats,American Curl
35,user35,cats,Korat
36,user36,cats,Burmilla
37,user37,cats,Japanese Bobtail
38,user38,cats,Pixie-Bob
39,user39,cats,Ragamuffin
40,user40,cats,Snowshoe
41,user41,cats,Serengeti
42,user42,cats,Toyger
43,user43,cats,Ukrainian Levkoy
44,user44,cats,Minskin
45,user45,cats,Napoleon
46,user46,cats,Highlander
47,user47,cats,Arabian Mau
48,user48,cats,Aegean
49,user49,cats,Ceylon
50,user50,cats,Khao Manee
51,user51,dogs,Labrador Retriever
52,user52,dogs,Golden Retriever
53,user53,dogs,German Shepherd
54,user54,dogs,Bulldog
55,user55,dogs,Poodle
56,user56,dogs,Beagle
57,user57,dogs,Rottweiler
58,user58,dogs,Yorkshire Terrier
59,user59,dogs,Boxer
60,user60,dogs,Dachshund
61,user61,dogs,Siberian Husky
62,user62,dogs,Great Dane
63,user63,dogs,Doberman Pinscher
64,user64,dogs,Shih Tzu
65,user65,dogs,Chihuahua
66,user66,dogs,Border Collie
67,user67,dogs,Australian Shepherd
68,user68,dogs,Cocker Spaniel
69,user69,dogs,Miniature Schnauzer
70,user70,dogs,Cavalier King Charles Spaniel
71,user71,dogs,Akita
72,user72,dogs,Alaskan Malamute
73,user73,dogs,Basset Hound
74,user74,dogs,Bernese Mountain Dog
75,user75,dogs,Bichon Frise
76,user76,dogs,Bull Terrier
77,user77,dogs,Chinese Crested
78,user78,dogs,English Setter
79,user79,dogs,French Bulldog
80,user80,dogs,Irish Setter
81,user81,dogs,Italian Greyhound
82,user82,dogs,Jack Russell Terrier
83,user83,dogs,Newfoundland
84,user84,dogs,Papillon
85,user85,dogs,Pekingese
86,user86,dogs,Pointer
87,user87,dogs,Pomeranian
88,user88,dogs,Saint Bernard
89,user89,dogs,Samoyed
90,user90,dogs,Shar Pei
91,user91,dogs,Staffordshire Bull Terrier
92,user92,dogs,Weimaraner
93,user93,dogs,Whippet
94,user94,dogs,Wire Fox Terrier
95,user95,dogs,Airedale Terrier
96,user96,dogs,Belgian Malinois
97,user97,dogs,Collie
98,user98,dogs,English Mastiff
99,user99,dogs,Flat-Coated Retriever
100,user100,dogs,Leonberger
```