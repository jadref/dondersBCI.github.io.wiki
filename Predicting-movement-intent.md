
***

***

***

***
# Summary

_Our goal is to identify brain activity patterns associated with consciously intending movement. In order to do this, we will develop a scientifically validated BCI system for the online prediction of movement intentions from brain signals. This system and the research results are then used to develop a demonstration for the general public to illustrate the connection between the signals generated in their brain and their physical movements in a simple but thought-provoking way. Both the scientific experiment and public demo are made as extensions of an existing open-source BCI development toolbox, allowing further development of these ideas in a collaborative fashion by both academics and the general developer community. This project will provide three distinct but interdependent deliverables: an academic paper, a public demo and open-source Brain-Computer Interfacing (BCI) development tools._

# The idea

Moving your body at will seems trivially easy. You probably do it all the time. You can knock on a table, stamp with your feet and flap your arms whenever you want to. But what mechanism enables you to initiate these movements? Moreover, how does this mechanism relate to your conscious experience of wanting to move? In this project, we investigate the relation between intending to move and the neural preparation for a voluntary movement. We aim to predict an intention to move before movement onset based on electroencephalogram (EEG) activity. These predictions will be fed back to a person using Brain-Computer Interfacing (BCI) techniques in order to investigate their awareness of intending to move at that moment in time. 

Our results will be used to create a scientific demo, targeted at a general audience and high-school children in particular. In this demo, participants get a chance to experience a BCI system hands-on by playing a computer game. In this game, participants try to beat a robot opponent. However, the robot is sneaky and can read the participant’s brain activity. As soon as it detects an intention to move, it moves before them, trying to outsmart the human opponent. This demo serves as a means to educate the general public about the neural mechanisms that underlie our ability to perform voluntary movements. The connection between a participant’s brain signals and their voluntary movements are made explicit to them by means of this game. 

We will communicate our scientific findings to the academic community through the publication of an open access academic paper. Furthermore, we will visit public events to communicate our findings to the general public by means of our demo. Both our scientific experiment and public demo will be implemented as extensions to an existing open-source BCI development toolbox, encouraging further development of our project ideas by both academics and the general developer community. This extended toolbox is made available to anyone with access to an EEG system. It can be used at home, during public events or in scientific experiments.

Moreover, our project results will help other scientific research on neuro-prosthetics.  Successful prediction of movement intent will provide us with faster and more convenient ways to control prosthetic devices or wheelchairs. Delays in activating an assistive device could be minimized by detecting movement intent early on, which potentially increases the therapeutic benefit by minimizing the time between motor planning in the cortex and the execution of that plan with the assistive device.

# The plan

## Decoding movement intent based on EEG activity

When we move, imagine to move or observe movement in other people, specific parts of our brain activate: the premotor, supplementary and primary motor cortex (summarized as ‘motor cortex’). As shown in Figure 1, these motor cortex areas are located in the top and central parts of your brain. When we perform voluntary movements, we typically see a readiness potential (RP) and event-related desynchronization (ERD) across the motor cortex. Interestingly, we typically see these brain signals before a person reports their feeling of wanting to move. This suggests that the brain starts preparing an act before a person experiences their intention to act (Libet et al., 1983). How exactly our conscious intention to move relates to these neural signals remains unclear.

![Figure 1. Schematic overview of the supplementary, premotor and primary motor cortex of the human brain](https://www.researchgate.net/profile/Janis_Daly/publication/224635326/figure/fig2/AS:302702602014721@1449181332228/Figure-21-The-major-cortical-regions-of-the-brain-over-which-EEG-electrodes-were-placed.png)

The RP is a slow negative cortical potential that is known to build up over the motor cortex as early as 2 seconds prior to movement onset (see Figure 2A). It can be divided into two components: the early RP, characterized by a slow negative slope, starting from 2 seconds before voluntary movement onset in the pre-supplementary motor area (pre-SMA) and the late RP, characterized by a steeper negative slope lateralized over the primary motor area which starts around 400 milliseconds before voluntary movement (Kornhuber & Deecke, 1965; Shibasaki & Hallett, 2006).

The ERD that is observed over the motor cortex indicates that the neurons in this part of the brain no longer fire in synchrony, leading to a decrease in neural activity across a specific frequency range (see Figure 2B). The frequency range in which this desynchronization is observed is called the alpha (8-12Hz) and beta (13-30Hz) bands. This alpha/beta ERD occurs around 1.5 - 2 seconds prior to movement onset and starts bilaterally over the motor cortex (Pfurtscheller & Aranibar, 1979). The beta ERD has been found to be contralateral prior to dominant hand movement as opposed to bilateral prior to non-dominant hand movement (Bai, Mari, Vorbach, & Hallett, 2005). These neural signals are typically not seen before movement onset when the movement was passive or involuntary (Müller et al., 2003; Shibasaki & Hallett, 2006).

Both the RP and ERD have been used to predict movement onset on a single trial level (Bai et al., 2011; Blankertz et al., 2006; Fried, Mukamel, & Kreiman, 2011; Lew et al., 2012; Schneider et al., 2013). Bai et al. (2011) were amongst the first to reliably detect the intention to move before movement onset based on EEG signals in real-time. They demonstrated that voluntary movement could be predicted on average 620 ± 250 milliseconds before its onset. 

![Figure 2. This picture is adapted from Bai et al., 2011. Here we see an example of an RP and alpha/beta ERD across the motor cortex for a single participant. The left bottom plot shows the RP at electrode Cz. The top left plot shows the development and location of the RP before movement onset (time 0 secs). The bottom right plot shows the alpha/beta ERD in blue followed by and ERS in red at electrode C3 after movement onset (time 0 secs). The top right plot shows the development and location of the ERD prior to movement onset. ](https://drive.google.com/uc?id=1tEyAzZhB3qqqmWgdEUf_shLDEinJCBuQ)

[buffer_bci](github.com/jadref/buffer_bci).  
[RP](en.wikipedia.org/wiki/Bereitschaftspotential) and 
[mu-wave](https://en.wikipedia.org/wiki/Mu_wave)
[EMG](https://en.wikipedia.org/wiki/Electromyography) activity
[naive-bayes](https://en.wikipedia.org/wiki/Naive_Bayes_classifier) 