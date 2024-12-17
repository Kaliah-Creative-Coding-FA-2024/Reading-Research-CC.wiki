FINAL DOCUMENTATION

P5 DESIGN: https://editor.p5js.org/kc4303/full/9sWMfj82Q

My original idea was to create a game similar to the NYT Wordle. I wanted to include the use of the Arduino for buttons and lights. However as  the prototyping for this progressed I was not satisfied with the outcome. Nonetheless, I still wanted to create a game. I was impressed by the use of E-ink devices on the subway. I began to research the use of E-ink and the benefits of using low-tech screens in contrast of OLED, LED screens etc. 

To further support my research, I collected data on the train based on the activities that people were doing during their commute. The data was collected over a week on days that I rode the train at least twice a day. 

The surveyed categories were: 

1. Using their phone
2. Playing Games on the phone
3. Nothing (observed if someone was not engaging in any verbal or physical activity other than sitting or standing on the train)
4. Reading (traditional print books) 

<img width="832" alt="Screenshot 2024-12-17 at 2 55 44 PM" src="https://github.com/user-attachments/assets/4754e0e9-ca51-43f5-8230-c9817aab491a" />

The second phase was to create a game that was inclusive of the subway patrons route. **The concept** of the game is to select the letter in the word that appears on the screen before the time runs out. The words on the screen will be stops along the riders route. 

For example: 

Fulton, Lafayette, Jay St-Metrotech, Hoyt Schemerhorn. 

The letter A-Z will fall in random order on the screen over the course of 60 seconds. Once the user has successfully selected the letters in the designated word they will be taken to a screen that says "You've arrived". Here they will also have the option of taking a picture of themselves as an "award". This feature engages the users camera as a final call to action before exiting the game. 

Additionally, directions were the rider should exit the station will also appear on the screen (ex, Exit station at Greene St). 

When the user does not successfully complete the game, they will receive a score of zero and the "Train Derailed" message. 

Design: 

I mimicked the design and coloration after what would be visible on an E-ink device. These devices typically use black and gray scale colors. This is a large part of the reason that E-ink devices are beneficial for the health of the eyes. I referenced some DIY technologist and engineers for the inspiration of the games layout (https://kevinlynagh.com/kindle-games/) 



Design & Style Ideation: 
 
<img width="405" alt="Screenshot 2024-12-17 at 3 16 59 PM" src="https://github.com/user-attachments/assets/03fb7fef-5eb0-45bd-b40b-fc463ef90440" />

<img width="432" alt="Screenshot 2024-12-17 at 3 17 59 PM" src="https://github.com/user-attachments/assets/b7e8f1ab-c8bf-4096-b4e1-26f314ed9a62" />

Most of the games made specifically using E-Ink devices used the following elements: 

Geometry or Symmetry of some sort. (The layout is always very clean and ofter time boxy/geometric)
Timers: Timers as simple metric of time, usually using black bold text
Words & Numbers: Due to the lack of 3D graphics, the use of words and numbers to describe what and how the game should be played is important. 
The font is often bold and lengthy and almost always black. 


Taking all of this into consideration, I knew that this the game would be displayed on a normal computer screen and decided to invert the color structure black on gray-scale to white on black. I think that this still captured the essence of E-ink technology. 

**Start of Game: **
<img width="660" alt="Screenshot 2024-12-17 at 3 26 56 PM" src="https://github.com/user-attachments/assets/5bfc9533-6a0e-43e9-b534-a39986f8ec89" />

During Game: 
<img width="649" alt="Screenshot 2024-12-17 at 3 28 35 PM" src="https://github.com/user-attachments/assets/87354767-5ba8-422a-8d85-573bbe3353be" />

**End of Game when player wins: **

<img width="615" alt="Screenshot 2024-12-17 at 3 30 46 PM" src="https://github.com/user-attachments/assets/3e8ff650-e58e-4494-8a02-253db143746f" />

(camera is engaged and direction will display)

**End of Game when player loses: **
<img width="629" alt="Screenshot 2024-12-17 at 3 26 15 PM" src="https://github.com/user-attachments/assets/4e51c811-08e0-469f-9678-d923e592dc49" />

Bibliography: 

Lynagh, Kevin. 2018. “Designing Apps for the E Ink Kindle.” Kevinlynagh.com. 2018. https://kevinlynagh.com/kindle-games/

Barr, Jeff. 2010. “Kindle: More than an E-Book Reader, It’s a Development Platform | Amazon Web Services.” Amazon Web Services. February 6, 2010. https://aws.amazon.com/blogs/aws/kindle-more-than-an-ebook-reader-its-a-development-platform/.

Karlo Jeđud. 2024. “Color E Ink Displays: Bringing Vibrancy to Digital Innovation - Soldered Electronics.” Soldered Electronics. January 29, 2024. https://soldered.com/learn/color-e-ink-displays-bringing-vibrancy-to-digital-innovation/?srsltid=AfmBOorJ2qJqiPRoXp2X2wrZiS2TP8gC8tYDUA0CCvI4NsGQl1dEw_Jd.







