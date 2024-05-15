# This page is no longer updated! See the latest installation guide for Windows [here](https://www.emulator.ws/installation/server-install-guide-windows) or Linux [here](https://www.emulator.ws/installation/server-install-guide-linux)!

Linux instructions have been provided [ahoiahoi](https://github.com/ahoiahoi), no support outside of this page will be given at this time.  
More information is provided on the [Windows](https://github.com/NexusForever/NexusForever/wiki/Installation) installation page.

Use your distributions package manager or download the runtime at https://aka.ms/dotnet-download


_Current instructions are for the **develop** branch_

### Server Setup
```
mkdir ${HOME}/git
cd ${HOME}/git
git clone https://github.com/NexusForever/NexusForever.git
cd NexusForever/Source
git checkout develop
framework_version=$(sed -n 's/.*>\(.*[0-9].[0-9]\).*/\1/p' NexusForever.Shared/NexusForever.Shared.csproj)
for server in WorldServer StsServer AuthServer; do 
        cd NexusForever.${server}
        cat ${server}.example.json > ${server}.json
        mkdir -pv bin/Debug/${framework_version}/
        ln -s ${PWD}/${server}.json ${PWD}/bin/Debug/${framework_version}/${server}.json
        cd ..
done

cd NexusForever.WorldServer/
sed -i -e "s|\(.*MapPath\": \"\)\(.*\)|\1$PWD/\2|" WorldServer.json
cp -a /path/to/tbl/files .
mkdir -pv bin/Debug/${framework_version}/
ln -s ${PWD}/tbl/ ${PWD}/bin/Debug/${framework_version}/
cd ..

export TERM=xterm
cd NexusForever.MapGenerator/
dotnet run /path/to/wildstar_directory/WildStar/Patch/
cp -a output ../NexusForever.WorldServer/map
cd ..

```

### Database Setup (**careful, drops existing nexus databases!**)

```
cd ${HOME}/git/NexusForever/Database/
chmod 755 ./scripts/bootstrap.sh
./scripts/bootstrap.sh
```

### Launching the Server
```
export TERM=xterm
cd ${HOME}/git/NexusForever/Source
for server in StsServer AuthServer; do
        cd NexusForever.${server}
        dotnet run&
        cd ..
done
cd NexusForever.WorldServer
dotnet run
```