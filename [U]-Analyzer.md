Placeholder for more info

# Pattern for match analyzer

Stage - <‎stage name‎>  
MP link: <<‎mplink>>

Example:

Some  
text  
above it  
Stage - Grand-Final  
MP link: <https://osu.ppy.sh/community/matches/1234567>
Some text  
below  
it  

# Warmup maps
In order to ignore warmup maps, you can either set specific map ids for warmup or set a warmup count (do not use both as this makes no sense and would result in skipping real plays)

- !config set AnalyzeWarmupMatches <count>
- !warmup add <beatmapid> [beatmapid] [etc.]
