# Connect to board
- Refer to MKS PWC V2.0/V3.0 User Manual. [click here](https://github.com/makerbase-mks/MKS-PWC/wiki/MKS-PWC-V3.0-user-Manual)

# Smoothieware config setting
- Add code to config file
  - switch.psu.enable                            true             # turn atx on/off
  - switch.psu.input_on_command                  M80              #
  - switch.psu.input_off_command                 M81              #
  - switch.psu.output_pin                        1.22             # open drain, inverted
  - switch.psu.output_type                       digital          # on/off only
  - switch.psu.failsafe_set_to                   0                # so the ATX turns off on a system crash
  - switch.psu.startup_state                     true