We've enabled two different modes for controlling an evaluation in the `rev-erlang` application.

## Manual mode

The manual mode is meant to perform step-by-step evaluations.

![Manual mode](https://github.com/mistupv/rev-erlang/blob/screens/manual-mode.png?raw=true)

To use this mode, just type the Pid (or Message Id) in the `Pid/MsgId` text box, then choose any of the fireable rules.
The fireable rule buttons are shown below the `Pid/MsgId` text box, and updated accordingly to the value of the identifier.

The identifiers are shown in the state in the following places:
* For processes, the Pid is the first element in the process tuple.
* For messages, the Message Id is the second element in the tuple (that always appears as the second element of the message).

For instance, in the process  
```
{2,[],{},
apply 'fact'/1
    (42),
[]}
```  
the Pid is `2`, and in the message
```  
(3,{'hello',1})
```
the Message Id is `1`.

## Automatic mode
The automatic mode is meant to evaluate complete programs in a fast manner.

![Automatic mode](https://github.com/mistupv/rev-erlang/blob/screens/automatic-mode.png?raw=true)

### Steps (forward and backward)
1. Introduce a number of steps `N` in the `Steps` text box.
1. Push the `Forward` or the `Backward` button.

`N` evaluation steps will be performed in the chosen direction.

### Normalize (forward)
The `Normalize` button performs automatic evaluations in the forward direction (note that the steps value is not used here).

Basically, the `rev-erlang` application ignores any actions related to scheduling messages when performing a normalizing evaluation. Hence, the evaluation stops when:
* The only possible actions are scheduling messages.
* The evaluation has been completed.