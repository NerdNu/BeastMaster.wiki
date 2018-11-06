To build BeastMaster:

 1. Install BlockStore in the local Maven repository, per Option 1 or Option 2, below.
 1. Check out the BeastMaster sources and build them with Maven:
   ```
git clone https://github.com/NerdNu/BeastMaster
cd BeastMaster
mvn
   ```


### Option 1: Install BlockStore from Sources

 1. Install BlockStore with Maven:
   ```
git clone https://github.com/bermudalocket/BlockStore
mvn install
   ```

### Option 2: Install Pre-Build BlockStore


 1. Download the JAR file from [the BlockStore project page](https://www.spigotmc.org/resources/blockstore.19494/).
 1. Install it in the local repository:
   ```
mvn install:install-file -DgroupId=net.sothatsit -DartifactId=blockstore \
    -Dversion=1.4 -Dpackaging=jar -Dfile=/path/to/BlockStore.jar
   ```
   * NOTE: Maven gets confused by the presence of a `pom.xml` file in the current working directory. 
     Run the above command somewhere else.

***
Start: [Home](https://github.com/NerdNu/BeastMaster/wiki) ⬩ Previous: [Configuration and Permissions](https://github.com/NerdNu/BeastMaster/wiki/Configuration-and-Permissions) ⬩ Next: [Build Instructions](https://github.com/NerdNu/BeastMaster/wiki/Design-Aesthetics)