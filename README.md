# Desafio-Phishing-DIO
# Phishing para captura de senhas do Facebook

### Ferramentas


- Kali Linux
- setoolkit

### Configurando o Phishing no Kali Linux
### Configurando o Phishing no Kali Linux:

- Acesso root: ``` sudo su ```
- Iniciando o setoolkit: ``` setoolkit ```
- Tipo de ataque: ``` Social-Engineering Attacks ```
- Vetor de ataque: ``` Web Site Attack Vectors ```
- Método de ataque: ```Credential Harvester Attack Method ```
- Método de ataque: ``` Site Cloner ```
- Método de ataque: ``` Custom Import ```
- Obtendo o endereço da máquina: ``` ifconfig ```
- URL para clone: http://www.facebook.com

### Resultado Obtido 

<img width="599" height="148" alt="passwd2" src="https://github.com/user-attachments/assets/cbb177fc-a2a6-4366-9d9c-92e51dbfc34c" />

### Obs: Foi necessario salvar a pagina html do facebook, e logo após editar o html apagando o script que estava bloqueando a visualização de senhas por meio do setoolkit, por conta disso não foi possivel utilizar o Método de ataque: Site Cloner
