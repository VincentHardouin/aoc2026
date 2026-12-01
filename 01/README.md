# AOC 2026

## Day 1 

Part one : 

```bash 
cat input_1.txt | jq -Rs 'split("\n") | map(select(length > 0) | tonumber) | reduce .[] as $n ({}; .[$n | tostring] += 1) | to_entries | sort_by(.value) | reverse | .[:3] | map(.key | tonumber) | reduce .[] as $n (1; . * $n)'
```

Part two : 

```bash
cat input_1.txt | jq -Rs 'split("\n") | map(select(length > 0) | tonumber) | reduce .[] as $n ({}; .[$n | tostring] += 1) | to_entries | sort_by(.value) | .[:3] | map(.key | tonumber) | reduce .[] as $n (1; . * $n)'
```
