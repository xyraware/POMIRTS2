# PLC drive and door state machines

This Automation Studio laboratory project contains C function blocks for drive status, door movement and indicator logic under `Logical/Libraries/DriveLib/`.

Read `DriveStateMachine.c` to follow how the enable input and masked status word select a command. `DoorStaetMachine.c` and `LedStateMachine.c` contain the related door and indicator logic. The source filenames retain their original spelling.

The repository also contains target-specific configuration and diagnostic files. The blocks depend on the vendor PLC types and generated library headers. A compatible runtime is needed to verify transitions and timing. Physical operation has not been validated in this portfolio review.
