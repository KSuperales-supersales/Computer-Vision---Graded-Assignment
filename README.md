# Computer-Vision---Graded-Assignment
This project involves the training of an Image model of 5 distinct objects (classes) and determining it's confidence percentages with what is shown.

# [Object Identifier Project]

## Project Description

This project involves using Google'es Teachable Machine to help classify the 5 given objects such as a; model stegasaurus, blue ram truck, time glass, model buffalo and the panic pete clown as the objects on my desk. 

## Classes Identified
List the objects your model was trained to identify:
* Class 1 (Panic Pete)
* Class 2 (Blue Ram 1500)
* Class 3 (Model Buffalo)
* Class 4 (Model Stegasaurus)
* Class 5 (Time Glass)


## Discussion & Reflection
*(Please answer the following questions thoughtfully)*

1.  **Model Performance & Iteration:**
    * How accurate was your first trained model?

  The accuracy is quite questionable since the training model was quite confusing because the stegasarus had a 65% familiarity rating and the time glass had a 30%. Despite taking over 50 screenshots of each object, the results reamined skwed on the third attempt.

  

    * What steps did you take to iterate and improve its performance? (e.g., added more images, diversified image types for a specific class).

I attempted to clear out the sampples and move the objects closer to the camera for a better view.
    
    * How did these changes affect the model's accuracy and confidence scores?

 Suprisingly, these changes held little to no effect in the final results.

  

2.  **Challenges & Observations:**
    * Which objects were the easiest for your model to learn and distinguish? Why do you think that was?

The Stegosaurus remained the easisest for the platform to recognize. By the third attempt, its accuracy jumped from 59% to 97%, whereas the other objects held lower results. 

Which objects were the most challenging? What made them difficult (e.g., similar shapes, variable appearances)?

  The Panic Pete clowna and the Blue Ram 1500 were the most challenging, even though I provided the model a 360-degree view of every object.

    
  * What happened when you showed the model an object it wasn't trained on? How did the confidence scores behave, and why is this significant?

When I shown a blue stress ball, the model showed a combination of percentages for Panic Pete, the Blue Ram 1500, and the buffalo. The Teachable machine liekly tried to incoporate all of the mentioned objects to it's advantage to predict "what" the foreign object is. 

4.  **Bias in AI:**
    * If you only trained your "mug" class with images of *your specific mug* (and didn't vary color, shape, etc.), how well do you think it would recognize other students' significantly different mugs? How does this illustrate the concept of bias being introduced through training data?

Depending on whether or not this would be YETI brand mug for example, those lines of products generally seem to be synonmous in their appearance, primarily with their shape and the branding on everything. Since mugs generally have the same shape of eachother, the Teaching Machine would have little to no difficulty of identifying the object based on other entries from "x" amount of students in question. Bias would indeed be prevalent through training data? hence why the "type" of information such as the amounts of men and women engineers that are hired, must be monitored to ensure it doesn't negatively affect the hiring process if AI were to be used for such cases. 

    * Imagine all your training images were taken in very bright, direct lighting. What might happen if you tried to use the model in a dimly lit room or with strong shadows? How does this relate to the robustness and potential biases of AI models?

The training data would either be better on it's accuracy or the complete opposite on lighting and camera positioning. If I were to have the camera facing the other direction (like the ability an iPhone does) in clear white lighting, the training data might have a chance of being more accurate of the samples provided. If it were darker, the results might be unreliable since the Learning Machine is more than likely not accustomed to shadows and poor camera quality. 

The bias enlies with the training data involved, if I were to use several bright and high-quality images in 4k, the learning model will be "biased" in believing that all other results should appear in a similar way at all times. In the real-world, this can make biometrics in partiuclar difficult if the data is trained on the employees mugshsot taken in a bright space, making the possibility to authenticate hard to do in darker environments causing it to potentially fail. This can lead to both safety and ethical implications if an employee needs access to their work phone if it is an emergency-situation. 

    

4.  **Model Limitations & Usefulness:**
    * What are some key limitations of the model you created?
  
  
  The limiations of the model I had created were the camera quality, the obstruction of my hand holding the object(s) and the lighting. This is more than likely the reason why my results were skewed atroiciously. 


    * Why is it useful to be able to download your trained model files (like `model.json`, `weights.bin`) and share them (e.g., via GitHub)? What does this enable?

Downlooading model files such as the model.josn and weights.bin makes the AI portable, meaning, it can function outside the boundaries of the training website and can be incorporated into cusomized apps or hardware. Sharing these files on GitHub can enable collobaroation with others to help improve upon the model, so that way it can run locally on a device.


    

5.  **Real-World Applications & Ethics:**
    * Brainstorm 2-3 real-world applications where a similar image classification model could be useful.
  
Manufacturing Quality Control: Parts that can efficiently be distinguished between "functional" and "defective" on an assembly line can help streamline everything effectively without missing any compneents automatically. 

Smart Waste Sorting: The Learning Machine can be inputted with images that can disinguigsed between; plasitc, paper and landfill to ensure the proper items are placed in the right sections for safe dispoal.

Navigation and Safety: AI modelcs can be trained to recongnize household hazards (e.g., legos, toys, rugs) to aler the user's phone. This would very useful the visually impaired or during a power outage when it is difficult to see.
  
   
    * Briefly discuss one ethical consideration that developers should keep in mind when building and deploying image recognition AI in the real world (e.g., related to fairness, privacy, misuse).

   Algroithmic fairness and Bias is a critical ethical conisderation for delvopers beccause the training data has to be diverse and not exclusive. If a model is trained under one-sided results (perfect or not), it is highly likely that the results will be biased since it is not taking results from other environements and people. In reality, this can lead to serious consequences such as secrity systems failing to differentiate authorized personnel from infiltrators or AI hiring tools unfairly filtering out qualfied candidates due to gender preference from flawed statistics. 


    
## (Optional) Challenges Faced / Interesting Discoveries
* Add any other specific challenges you encountered or interesting things you discovered during this lab.

## (Optional) Screenshot
