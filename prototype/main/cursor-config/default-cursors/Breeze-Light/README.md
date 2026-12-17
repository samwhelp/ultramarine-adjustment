

# Cursor Config

* [Config File Path](#config-file-path)
* [Fedora Package](#fedora-package)
* [Usage](#usage)




## Config File Path

| Config File Path |
| ---------------- |
| [/usr/share/icons/default/index.theme](./asset/overlay/usr/share/icons/default/index.theme) |


| Config File Path |
| ---------------- |
| [~/.icons/default/index.theme](./asset/overlay/usr/share/icons/default/index.theme) |
| [~/.local/share/icons/default/index.theme](./asset/overlay/usr/share/icons/default/index.theme) |


run

``` sh
rpm --query --file /usr/share/icons/default/index.theme
```

show

```
libXcursor-1.2.3-5.fc45.x86_64
```

run

``` sh
dnf provides /usr/share/icons/default/index.theme
```




run

``` sh
rpm -ql libXcursor
```

show

```
/usr/lib/.build-id
/usr/lib/.build-id/fe
/usr/lib/.build-id/fe/a938f475a149fa64647de78dd4e2ee75f88f6c
/usr/lib64/libXcursor.so.1
/usr/lib64/libXcursor.so.1.0.2
/usr/share/doc/libXcursor
/usr/share/doc/libXcursor/AUTHORS
/usr/share/doc/libXcursor/COPYING
/usr/share/doc/libXcursor/README.md
/usr/share/icons/default
/usr/share/icons/default/index.theme
```

run

``` sh
dnf repoquery -l libXcursor
```




## Fedora Package

Search: [libXcursor](https://packages.fedoraproject.org/search?query=libXcursor)

| Fedora Package |
| -------------- |
| [libXcursor](https://packages.fedoraproject.org/pkgs/libXcursor/libXcursor/) |




run

``` sh
dnf search cursor-theme
```

show

```
Updating and loading repositories:
Last metadata expiration check: 0:17:29 ago on 2026-12-17 13:24:38.
Repositories loaded.
Matched fields: name
 adwaita-cursor-theme.noarch	Adwaita cursor theme
 bibata-cursor-theme.noarch	Open source, compact, and material designed cursor set
 bluecurve-cursor-theme.noarch	Bluecurve cursor theme
 breeze-cursor-theme.noarch	Breeze cursor theme
 google-black-cursor-theme.noarch	An opensource cursor theme inspired by Google.
 oxygen-cursor-themes.noarch	Oxygen cursor themes
```




## Usage


### install

run

``` sh
./install.sh
```

or run

``` sh
make install
```


### package-install

run

``` sh
./package-install.sh
```

or run

``` sh
make package-install
```


### asset-install

run

``` sh
./asset-install.sh
```

or run

``` sh
make asset-install
```


### prototype-install

run

``` sh
./prototype-install.sh
```

or run

``` sh
make prototype-install
```


### config-install

run

``` sh
./config-install.sh
```

or run

``` sh
make config-install
```
