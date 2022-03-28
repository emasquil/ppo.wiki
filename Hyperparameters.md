In [cleanrl](https://github.com/vwxyzjn/cleanrl/blob/master/cleanrl/ppo.py):
- num_training_iterations is 48
- max_rollout is 128.
- the number of epochs is 4.
- the batch_size is 128.
- the learning rate is 2.5e-4.

We have to keep in mind that:
- they have several environments running in parallel.
- they have an entropy bonus term.
- the hyper-parameters are for CartPole-v1.
