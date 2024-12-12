**# Combat Tracking!**

 After clicking on the Combat Tracker element in the navbar you will be routed to the following page: 

![image](https://github.com/user-attachments/assets/4490c638-f59f-4ccd-8609-92e48ee93ab4)

This page is more simplistic than the others. It enables the user to create a document containing information regarding a combat encounter, storing information such as the name of the encounter, the number of fighters as well as their associated details. It also allows the user to access any previously saved or created combat encounters which will be loaded in from my server on **MongoDB**. Each will be displayed sequentially below the explanation and create session buttons on the page.

![image](https://github.com/user-attachments/assets/ab462b81-496a-448d-9799-90513fa8dc3f)

You will notice on the individual cards the details of the encounter are displayed, such as:

**- Encounter Name**

**- Number of fighters**

While it may seem empty right now, the user is able to access the details of this session by hitting the **Play** button on the session. Doing so brings them to this page: 

![image](https://github.com/user-attachments/assets/436ac2eb-e66a-4180-8640-456bea0f5090)

This is where the full details of the encounter are displayed. In particular it focuses on the fighters & their details such as:

**- Fighter Name**

**- HP**

**- Initiative**

This page also holds the functionality of being able to add a new fighter on the fly. All fighters will then be ordered based on their initiative in a descending order. When the user is done playing this encounter for now they can click the **Save Encounter** button to save everything and return at a later date

Up at the top of the page, if you click the **Create New Encounter** Button, you'll be greeted with the following:

![image](https://github.com/user-attachments/assets/53a8abc7-c6bf-4a2e-9952-fe95a87209cb)

A text box providing an explanation of each of the details of combat, as well as an area where one can enter the details to create a new encounter as well as adding fighters to this particular encounter, each with the following attributes:
- Fighter Type - who is this person?
- Fighter HP - How much health do they have?
- Fighter Initiative - Helps you handle whose turn it is

![image](https://github.com/user-attachments/assets/416d5f1f-ad04-4578-943b-bce88ccd97fe)

You'll notice that any of the fighters you add will be displayed beneath in a specific section labeled **Fighters**

![image](https://github.com/user-attachments/assets/7b318041-d66c-46c4-82e7-cb4c8e9621a5)

Upon clicking the save encounter button you will be redirected to the main combat tracking page and if you scroll down you'll see your brand new created encounter! Showing the name and the number of people currently locked in combat.

![image](https://github.com/user-attachments/assets/1674b862-963c-4d62-9a62-919dfd887f2f)

From here you can play the session or you can delete it if the encounter is over
