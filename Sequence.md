# Sequence endpoint 
endpoint: /sequence

This document describes the sequence string that baddy expects to get to play a sequence/abort current one.  
You can either send a Sequence object or an Abort one.

## Sequence object
#### sequence json object sample
```json
{
    "Type": "SEQ",
    "Strokes": [ 1, 2, 3, 4, 5, 6, 7, 8, 9, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 1, 2 ],
    "Speeds": [ 1, 1, 2, 3, 4, 5, 6, 7, 8, 9, 1, 1, 2, 3, 4, 5, 6, 7, 8, 9 , 1],
    "LoopMode": 0
}
```

#### abort object sample
```json
{
    "Type": "ABT"
}
```

__Strokes__ get values from 1 to 9, 0 when no strokes configured.  
__Speeds__ get values from 0 to 5.

- Speed 0 stands for every 0.5 sec
- Speed 1 stands for every 1 sec
- Speed 2 stands for every 1.5 sec
- Speed 3 stands for every 2 sec
- Speed 4 stands for every 3 sec
- Speed 5 stands for every 4 sec
- Other speeds are just place holders for future in case we need to reallocate speeds differently

__LoopMode__ O means no loop, 1 means loop, 2 means random loop