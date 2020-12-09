# Welcome to the miney wiki!

Miney is currently not very usable and needs some work. 

Here's a list of todos, every help is appreciated.

## Miney
- [ ] Good documented examples
- [ ] (low) Implement Secure Remote Password protocol to replace plain passwords
- [ ] backup/restore ability with rollbacks
- [ ] (height) Sending long strings to mineysocket (current limit: 8192 bytes http://w3.impa.br/~diego/software/luasocket/udp.html#receive) 
- [ ] Events (Status: Some predefined done)
    - [ ] Activate events as login parameter (defaults to false, cause all events has to be processed, or the buffer overruns and connection drops -> not compatible with interactive python console)
    - [ ] Predefined
        - [ ] Player joined, died
    - [ ] Register custom events on runtime
- [ ] setup.py commands: upload to pypi

### Player
- [x] ~player fly mode~
- [x] ~Add items/tools to inventory~

### Node
- [x] ~bulk node setter~
- [ ] vector node setter

## Documentation
- [x] ~Readthedocs doesn't render autoclass~
- [ ] Installation instructions for different OS
- [ ] Examples everywhere

## Miney portable distribution
- [ ] Release a miney distribution for windows
  - [x] ~Release a launcher (a start application for minetest and idle)~
  - [ ] Add minetest mods for:
    - [ ] Animals/Mobs
    - [ ] Creative/survival mode switching
- [ ] Release a miney distribution for linux
- [ ] Release a miney distribution for macos
