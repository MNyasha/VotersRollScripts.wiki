import pandas as pd 
import os   #



os.chdir()  # point python to folder with national voters roll.Put path to folder as a string inside brackets. 
fileNames = os.listdir() #get name of national voters roll. In folder should only have the voters roll. 
IDNum = []
Data = pd.read_csv(fileNames[0])  #read entire voters roll. Saved it as a csv file.Should have at least 4gb of ram
National_ID_Numbers = Data['ID Number'] #read the column with ID numbers 
Region_Of_Birth = []  #declare empty list which will store region of birth once that information is extrated from ID numbers
Sequential_ID = [] #declare empty list which will store sequential ID/serial number for the district someone was born in. extracted from ID numbers also

#iterate through national ID numbers and split them into Region of Birth, Sequential ID, and last three letters. 
#if your ID number is 63-137519 -M75. The 63 means born in Harare province, 137519 is a serial number unique to district you were born in.
# M75 consists of a modulo 23 check digit which is the letter M here. 75 is district your father/mom comes from. In this case father is from Mutare
for i in range(len(National_ID_Numbers)):
    ID_Num = National_ID_Numbers[i] #read ID number 
    IDNum =ID_Num.split("-")  #split it into the three sections I described above
    Region_Of_Birth.append(IDNum[0]) #extract region of birth 
    Sequential_ID.append(IDNum[1]) #extract sequential ID 
    
        
count = 0 # counter for instances with same region having same sequential ID. This will be an invalid ID      
Sub_VotersRoll = pd.DataFrame #declare an empty data frame. We will populated with instances of invalid National ID 
#District is a list of all the regions of birth in Zimbabwe.  
District = ['63','08','07','44','13','42','75','50','34','05','71','15','45','11','61','68','18','25','80','43','49','47','48','59','85','32','38','24','37','70','86','04','14','13','27','22','54','83','06','35','79','41','53','73','84','02','56','28','21','39','19','77','26','23','29','58','03','66','67']
Data['Sequential ID'] = Sequential_ID #add to voters roll column with sequential_ID of the ID num
Data['Region of Birth'] = Region_Of_Birth #add to voters roll column with region of birth 

del Region_Of_Birth #delete them because of memory issues
del Sequential_ID  #delete them because of memory issues


for z in range (len(District)): #iterate through districts 
      Same_Reg_Birth_Data =Data[Data['Region of Birth']==District[z]] #create a data frame of voters born in same region
      Frequency_DOB = Same_Reg_Birth_Data['Sequential ID'].value_counts() #in this data frame look for frequency of Sequential IDs for each district. Clean voters roll should have 1 through out
      counts_Fre = Frequency_DOB.values #get the frequency values for each Sequential ID 
      for h in range(len(Frequency_DOB)):
          if counts_Fre[h] > 1 : #if a sequential ID appears more than once
             count = count + 1  #increment counter for instances with same sequential_ID in a region. Shouldn't happen. 
             U=Same_Reg_Birth_Data[Same_Reg_Birth_Data['Sequential ID']==Frequency_DOB.index[h]] #grab the data for the voters like this
             Sub_VotersRoll.append(U) # put this data into a data frame which can later be written to CSV file
     



