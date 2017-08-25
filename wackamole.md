# Wack-a-mole

An extensive prior literature has shown that neural signals in the brain (particularly the readiness-potential (RP) or [Bereitschaftspotential](en.wikipedia.org/wiki/Bereitschaftspotential)) *precede* and are predictive of up-coming movements.  For the RP it was shown in the seminal work of [Libet et. al (1983)](en.wikipedia.org/wiki/Benjamin_Libet) (since replicated numerous times) that the RP is detectable up to 2 seconds before a future movement and which is significantly earlier (up to 1s) than a subject is aware that they are about to move.  Much as been made of this result and it's implications for *free-will* (or *free-wont*).

Our aim in this project is to use BCI techniques to detect the neural-signals associated with up-coming movements and then feedback this prediction information to the subject to; firstly assess the subjects own awareness of their intention to move, secondly to make a simple demonstration system for the general public to allow them to explore the relationship between their brain and their actions.  

## Wack-a-mole public demostration game

For the second of these objectives we will use a variant of the [wack-a-mole](en.wikipedia.org/wiki/Whac-A-Mole) fairground game.  
![wack-a-mole](https://upload.wikimedia.org/wikipedia/commons/thumb/e/ef/Whac-A-Mole_in_China_01.jpg/300px-Whac-A-Mole_in_China_01.jpg)

In this game 'moles' randomly pop-up from the ground and the player has to hit (wack) them as fast as possible before they hide again in the ground.  In our BCI based varient of this game the moles will hide when the system detects the user is about to move -- essentially making it impossible for the user to hit the moles.  By turning the brain-based predictions on/off and (if possibly) varying the time before the users initiates their movement at which the prediction is generated, we can show the users how signals from their brain can be used to detect what they are trying to do.  Further, we expect interesting subjective effects in the users depending of whether the prediction is before or after their subjective awareness of there intended movement.  Specifically;
1. if the prediction is *before* the users *awareness* of their intentions, then the user will *not* feel that the system is predictive of their movements, even when objectively they are unable to wack-a-mole.
2. if the prediction is *after* the users *awareness* of their intentions but before they start moving, then the user will feel like the system is aware of their intentions even before they start moving.
3. if the prediction is *after* they start moving, then the user will feel like the system is just detecting their movements

# Project Planning

## Stage 1: Build non-brain wack-a-mole demo
Here we will develop a simple wack-a-mole game which encourages the user to perform in the way we want.  Specific objectives for the game are;
* Spontaneous, non-cued movements - there should be no stimulus cues for the user to determine there movements from.  Thus either the stimulus should be fixed, or change in a non-informative fashion.
* 5+ seconds between trail-start and subject movements -- for the EEG analysis we would like (most trials) to have a relatively long time between trial start and the user making their movements.
* Fun and motivating -- the game should be fun so the user is willing to play it for long enough to get a large enough set of movement examples to train our BCI.

To achieve all these objectives we propose to make a computer based of the 'high-five' [down low, too-slow](en.wikipedia.org/wiki/High_five) joke/game.
![down-low-too-slow](https://i.imgur.com/nd8Dq.jpg)

In the computerized version of this game there will be 2 competing players, with competing objectives.  
1. *The user*.  The users objective will be to hit a button *before* the computer does.  Every-time they do this they will get (some) points.  To motivate the user to *wait* before pressing the button the score they get will be increased the longer they wait to move.  Further, the user will be instructed that the computer is a *learning system* which will try to predict when they will move in the future to avoid getting hit, thus the should try to be unpredictable.  
2. *The computer*.  The computers object will also be to hit a (virtual) button *before* the user does.  Every time the manage this they will get some points.  Further, to motivate *waiting* before moving away the score the computer gets is also dependent on the time since trial start, thus the computer is also encouraged to wait as long as possible before pressing the button.  Based on the users movements the computer will learn a model of the users movements and use this to learn a stochastic policy for when to hid in order to maximise it's score.

### Stimuli

We invisage 2 versions of this experiment, a more abstract version for scientific experiments, and a prettier version for public demos.
* Experimental Version: This is very simple.  A fixation cross which changes color to indicate trial start and when an agent has 'pressed' a button.  After the button press the 'time-since-trial-start' will be reported and a score awarded to the agent (user/computer) who pressed the button first.  
* Demo version: This is essentially the same as the experimental version, but made to look much better.  Things to change include; computer and player avatars on screen at all times with current scores above them.  Pile of coins in the middle of the screen which grows over time to indicate the increasing score available.  Animation of the coin pile moving to the correct avatar when the 'win' a round, with associated 'hand' moving rapidly to collect the coins.

### Computer learning algorithm

The computer needs to learn from the users actions to try to predict them in the future.  This could be done in many ways, however the simplist is to just keep statistics (possibly with a limited memory) of when the user has moved in the past.  The computer will then use this model to 'guess' when the user will move in this trial.  Note, as there are two learning systems in this game (the computer and the user) thus we have a [game theory](en.wikipedia.org/game_theory) problem.  For the computer we could try to solve this problem *optimally* (given it's user model).  However, for a simple first implementation the following strategy should suffice;
1. 'Draw' a user-move time, /t/, from the current empirical distribution of user moves
2. Schedule the computer move to be /t/-.2s so it should occur just before the user moves  

# Stage 1.1:  Game evaluation
Run a behavioural pilot of the game with (say) 5 users.  Including a questionnaire to look at;
* If the game is fun
* If the users-moves are sufficiently 'slow'
* If the learning algorithm is effective in that it is able to compete effectively with the user

# Stage 1.2: EEG data-gathering
After the successful behavioural pilot we will run an EEG pilot with (say) 5 users.  This will be *identical* to the game-evaluation except for the addition of (subitably event labelled) EEG recordings.  These recordings will then be used to train and evaluate EEG based decoding algorithms which can predict the users up-coming actions.

# Stage 2: EEG based prediction algorithm development
The data-set gathered in [Stage 1.2]() and others gathered in previous research will be used to develop a system able to accurately predict a users up-coming action from the measured EEG, and integrate it into our on-line BCI platform [buffer_bci](github.com/jadref/buffer_bci).  Key points for this system are;
* Probabilistic estimates of the users movement-intention
* Detection of multiple independent signatures of movement-intention -- as a minimum this should include;
  * the [RP](en.wikipedia.org/wiki/Bereitschaftspotential) and 
  * the movement related ERD/S such as the [mu-wave](https://en.wikipedia.org/wiki/Mu_wave)
  * arm-muscle [EMG](https://en.wikipedia.org/wiki/Electromyography) activity
* Adaptive thresholding for the EEG based measures to cope with [train-test-transfer]() issues. Ideally this threshold should be optimised to hit a target False-positive-rate (FPR).  Simple way to do this is with adaptive percential-filter (so the threshold is such that, say, 99% of predictions are below the threshold.)
* Fusion of information from multiple information modalities -- as a minimum the RP, ERD and user-action-model.  Given probabilistic models and assuming (conditional) independence of the information sources this can be done with a simple [naive-bayes](https://en.wikipedia.org/wiki/Naive_Bayes_classifier) style output combination.

# Stage 3: EEG based prediction experimental validation
After algorithm development and evaluation on off-line data we will move to on-line experiments.

# Stage 4: EEG based experiments + FES?

# Stage 5: Public demo-experiments
The basic technique validated in [Stage 3]() will need some enhancements for public demos.  Planned additions include;
* Automatic visualizations of the EEG ERP/ERDs and users action distributions.
* Experimenter tunable setting for the EEG based prediction thresholds to try and move the relative prediciton time

