# Hallintaliittymä sivuston ylläpitäjälle

1. Asennetaan Curl, joka puuttuu oletuksena Debian-jakelusta
```shell
apt update
apt install curl
```
2. Haetaan Curl-komennolla Webminin asennusskripti Githubista ja suoritetaan se
```shell
curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
sh webmin-setup-repo.sh
```
3. Asennetaam Webmin
```shell
apt-get install --install-recommends webmin usermin
```