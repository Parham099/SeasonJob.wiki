# Plugin Video (This video for v2.0.0 bugs are fixed at v3.0.0)
https://youtu.be/YoyzRJ2In7A?si=mT35zt9tTkGVwdrJ

# How Use PlaceHolders?
Install placeholder api plugin and add seasonjobsExpansion to expansion folder

# How Depend?
Add plugin jar file to src folder and use this in pom.xml
```xml
        <dependency>
            <groupId>ir.parham</groupId>
            <artifactId>seasonjob</artifactId>
            <version>3.0.0</version>
            <scope>system</scope>
            <systemPath>${project.basedir}/src/SeasonJob-3.0.0.jar</systemPath>
        </dependency>
```

# SeasonJobs-Api

Support SeasonJob Plugin After 1.1.1 Version!

# Admin Commands (Before v3.0.0)
- /job admin create <name> <prefix> <suffix> <member-size> <playtime> <max-warn>
- /job admin delete <name>
- /job admin set <name> <prefix> <suffix> <member-size> <playtime> <max-warn>
- /job admin setjob <name> <new job>
(removed at next to the 3.0.0)


# Commands
- /job invite <user> <job name>
- /job kick <user>
- /job warn <add/take/clear> <user>
- /job leave
- /job deny
- /job accept
- /job info ?username?
- /job listmembers ?job?

# Permissions
- seasonjob.info
- seasonjob.depromote.<job>
- seasonjob.promote.<job>
- seasonjob.warn.<job>
- seasonjob.kick.<job>
- seasonjob.listmembers
- seasonjob.invite.<job>

# PlaceHolders
- %seasonjobs_name% get player job name
- %seasonjobs_prefix% get player job prefix
- %seasonjobs_suffix% get player job suffix
- %seasonjobs_playetime_p_sec% get player playtime in job to sec
- %seasonjobs_playetime_p_min% get player playtime in job to min
- %seasonjobs_playetime_p_hours% get player playtime in job to hours
- %seasonjobs_warns% get player warns
- %seasonjobs_warns_max% get player job max warns
- %seasonjobs_listmembers_size% get player job members
- %seasonjobs_listmembers_max% get player job max member size

You can create addons with api and upload in spigot :). for create the best roleplay job plugin! #first_rp_plugin 
