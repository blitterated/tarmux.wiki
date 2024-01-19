# TarMux Bash Crib Sheet

__NOTE:__ This is just a historical record of when I gave up on shell scripting for personal tools.

Path to `tarmux` repository:

| Context | Path |
| ------- | ---- |
| Windows | `D:\cygwin64\home\<user>\dev\blitterated\tarmux` |
| Cygwin  | `~/dev/blitterated/tarmux/` |

Create link to script under `/usr/local/bin`:

```sh
cd /usr/local/bin/
mkdir tarmux && cd $_
ln -s "${HOME}/dev/blitterated/tarmux/src/tarmux" tarmux
```

Add script to `PATH`by running the following from `.bashrc`:

```sh
PATH=$PATH:/usr/local/bin/tarmux
export PATH
```


------------------------------------------------------------


[linux - for each dir create a tar file - Stack Overflow](https://stackoverflow.com/questions/15936003/for-each-dir-create-a-tar-file)

```sh
find . -maxdepth 1 -mindepth 1 -type d
```

```sh
find . -type d -maxdepth 1 -mindepth 1 -exec tar zcvf {}.tar.gz {}  \;
```


------------------------------------------------------------


```sh
find . -maxdepth 1 -mindepth 1 -type d
```

```sh
find . -maxdepth 1 -mindepth 1 -type d | cut -c 3-
```

```sh
find ./ -maxdepth 1 -mindepth 1 -type d -exec basename {} \;
```


------------------------------------------------------------


Doesn't work...

```sh
folders=($(find . -maxdepth 1 -mindepth 1 -type d -exec basename {} \;))
separator='" "'
head=${folders[0]}
tail=${folders[@]:1}
echo -n "targets=(\"${head}"
printf "%s" "$head" "${tail[@]/#/$separator}"
echo -n $folders[1]
```

------------------------------------------------------------


[How to join() array elements in a bash script - DEV Community](https://dev.to/meleu/how-to-join-array-elements-in-a-bash-script-303a)

```sh
joinByString() {
  local separator="$1"
  shift
  local first="$1"
  shift
  printf "%s" "$first" "${*/#/$separator}"
}
```

------------------------------------------------------------


```
folders=($(find . -maxdepth 1 -mindepth 1 -type d -exec basename {} \;))
echo -n 'targets=("'
echo -n $(joinByString '" "' ${folders[*]})
echo -n '")'
```


------------------------------------------------------------


Doesn't work with filenames with spaces

```sh
folders=($(find . -maxdepth 1 -mindepth 1 -type d -exec echo "\"$(basename {})\"" \;))
echo "targets=(\"$(joinByString '" "' ${folders[*]})\")"
```


------------------------------------------------------------


```sh
for folder in "${folders[@]}"
do
    echo "${folder}"
done
```

```sh
for folder in "${folders[*]}"
do
    echo "${folder}"
done
```

```sh
for folder in "${folders}"
do
    echo "${folder}"
done
```

```sh
for ((i = 0; i < ${#folders[@]}; i++))
do
    echo "${folders[$i]}"
done
```


------------------------------------------------------------


```sh
shopt -s nullglob; targets=(*/); shopt -u nullglob; echo "${targets[@]}"
```


------------------------------------------------------------


```sh
cd "/cygdrive/f/source code/Java/workspace.eclipse_2.1"

targets=('Angelfire Grabber' 'HyperStar Polytope Slicer' Jump Tyler)
dest="/cygdrive/d/src/Tardis/Java/workspace.eclipse_2.1"

for folder in "${targets[@]}"
do
    tar zcvf "${dest}/${folder}.tgz" "${folder}"
done

tar zcvf "${dest}/eclipse_metadata.tgz" ".metadata"
```


------------------------------------------------------------


```sh
cd "/cygdrive/f/source code/Java/workspace.old"

dest="/cygdrive/d/src/Tardis/Java/workspace.old"

find . -type d -maxdepth 1 -mindepth 1 -exec tar zcvf "${dest}/{}.tgz" {}  \;
```


------------------------------------------------------------


```sh
cd "/cygdrive/f/source code/Java/workspaces.2006"

dest="/cygdrive/d/src/Tardis/Java/workspaces.2006"

find . -type d -maxdepth 1 -mindepth 1 -exec tar zcvf "${dest}/{}.tgz" {}  \;
```


------------------------------------------------------------


```sh
cd "/cygdrive/f/source code/Java/workspaces.2007"

dest="/cygdrive/d/src/Tardis/Java/workspaces.2007"

find . -type d -maxdepth 1 -mindepth 1 -exec tar zcvf "${dest}/{}.tgz" {}  \;
```


------------------------------------------------------------


```sh
cd "/cygdrive/f/source code/Java"

dest="/cygdrive/d/src/Tardis/Java"

targets=("jvmstat" "SmoothTeddy" "stellation_src" "Tyler")

for folder in "${targets[@]}"
do
    tar zcvf "${dest}/${folder}.tgz" "${folder}"
done
```


------------------------------------------------------------


# I HATE BASH

### So I switched to Ruby instead


------------------------------------------------------------


```ruby
 Dir.glob('*').select { |f| File.directory? f }
 Dir.glob('*').select { |f| File.directory? f }.each { |f| puts f }
```

 
------------------------------------------------------------


```ruby
destFolder = "/cygdrive/d/src/Tardis/old-work-src"

Dir.glob('*').select { |f| File.directory? f }.each do |f|
  tarCmd = %(tar -I 'gzip -9' cvf "#{destFolder}/#{f}.tgz" "#{f}")

  Open3.popen3("bash") do |in, out, err, wt|
  
    out_thr = Thread.new { out.each {|l| puts l } }
    err_thr = Thread.new { err.each {|l| puts l } }
  
	in.puts(tarCmd)
	
    wt.value
  end
end
```


------------------------------------------------------------


```ruby
 class String
   def red
     "\e[31m#{self}\e[0m"
   end
 end
```


------------------------------------------------------------


```ruby
  6 class TarMuxCLI
  7 
  8 end
```


------------------------------------------------------------

Moving `ssh` keys from mac to win:

1. Copy over keys
1. Change paths to ~/.ssh in ~/.ssh/config to reflect new home directory
1. Change permissions on key files

```text
pete@BUMBLEBEE ~/.ssh
```

```sh
find -type f ! -name "*.*" -exec ls -l {} \;
```

```text
-rwxr-xr-x 1 pete None 3381 Jun 10  2019 ./audi0n_rsa
-rwxr-xr-x 1 pete None 1679 Mar 16  2014 ./bb_rsa
-rwxr-xr-x 1 pete None 3381 Jul 23  2019 ./bitbang_rsa
-rwxr-xr-x 1 pete None 566 Dec 27 20:57 ./config
-rwxr-xr-x 1 pete None 411 Nov 18  2021 ./id_ed25519
-rwxr-xr-x 1 pete None 1675 Jun 12  2013 ./id_rsa
-rwxr-xr-x 1 pete None 3389 May 29  2019 ./ipb_rsa
-rw-r--r-- 1 pete None 1672 Dec 27 20:51 ./known_hosts
-rwxr-xr-x 1 pete None 1766 Sep 10  2017 ./peteyoung_rsa
-rwxr-xr-x 1 pete None 1679 Sep 18  2017 ./vultr_rsa
```

```sh
find -type f ! -name "*.*" -exec chmod 0400 {} \;
```

__Resources:__
------------------------------------------------------------

* [We updated our RSA SSH host key - The GitHub Blog](https://github.blog/2023-03-23-we-updated-our-rsa-ssh-host-key/)
* [SSH Error “permissions are too open” for Private Key File | Baeldung on Linux](https://www.baeldung.com/linux/ssh-key-permissions)