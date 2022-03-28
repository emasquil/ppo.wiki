In cleanrl:

    num_training_iterations is 48 instead of 5.
    max_rollout is 128 instead of 300 (200 in reality).
    the number of epochs is 4 instead of 5.
    the batch_size is 128 instead of 32.
    the learning rate is 2.5e-4 instead of 1e-3.

We have to keep in mind that:

    they have several environments running in parallel.
    they have an entropy bonus term.
    the hyper-parameters are for CartPole-v1.
