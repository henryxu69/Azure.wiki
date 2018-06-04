# Project Requirements

An environment should be developed and deployed, to support Eyal's internal Database Dev Course training program.

1. The environment should be able to invite new trainee to the program

2. After joining the program, the invited trainee should be assigned with a VM to access the training material and required tools

    - The VM should be created from predefined templates

    - The VM should be able to start automatically, at a specific time every weekday
        > If required, the VM should be able to start on weekend manually

    - The VM should be able to shut down automatically, at a specific time every day
        > If required, the shutdown should be able to be postponed or canceled, on certain date or date range.

    - The VM sizes should be limited.

3. The trainee should be assigned with a specific VM all through the training program

4. Upon completion of training, the trainee should be removed from the environment
    > The VM assigned to the trainee should also be removed.

5. The deployment of environment and subsequent procedures such as inviting trainee, creating VM, assigning VM, and etc. should be automated