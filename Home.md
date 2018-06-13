Welcome to the to-do-list wiki!


# Pay attention when you use to-do-list !




### 0.0 Requirement for using this.
* python(version>=3.6)
* click (*pip install click*)
* colorama (*pip install colorama*)


-----





## 1. Explanation about command.



### 1.1. View Basic Command  Format and Explanation.    

  please keep this format.    


* ` potato ` : Show Main Page & Introduction.  

* ` potato --help ` : Show help.    
 You can also use with ` show ` and ` remove ` command, like ` potato show --help `.

* ` potato make ` : Make a new plan. Questions for additional input will appear.    

* ` potato show ` : Print all your plans.  

- > ` potato show --pg [number] ` : Print the page of which you entered.  
- > ` potato show --cat `: Show All categories and print category that only you want to find.  
- > ` potato show --uf ` : Print your unfinished plans.  
- > ` potato show --f ` : Print your finished plans.  


* ` potato remove [index]  `: Remove your plan that index number is [number]. 

- > ` potato remove --all ` : Remove all your plans.

* ` potato modify  [number] ` : Modify your plan that index number is [number].

* ` potato find [text] ` : Find your plan that includes [text].

* ` potato detail [number] ` : Show details of plan that index number is [number].  
 
 

  

-----------------------------------------

### 1.2. Additional rules that you have to keep while you use this program.  



#### 1.2.1. Due Date insertion Format   

- > please keep this format.


* ` YYYY-MM-DD/HH:MM `

* ex1) 2018-12-25/11:13 -> *o*

* ex2) 20131-144-13/123:344 -> *x*      

-----------------------------    

#### 1.2.2. More Specification  To Use Category   

Explanation for using Category.     

You can make category in this progress.     
- ` potato Description YYYY-MM-DD/HH:MM Category `    

And you can see the that category tab is added.        


----------------------    


## 2. Explanation about others.
---------

### 2.1. Explanation about Status.   

Explanation about Status.

* ` In progress ` : This plan is in progress.  

* ` Done ` : This plan is Done.  

* ` Overdue ` This plan is timed out.  


------------------   


### 2.2. View Details  

We can only view up to 12 characters of Description and 7 characters of Category with ` potato show  `.    

Then, We can view the full characters of Description and Category with the ` potato detail `    


-------------------  

### 2.3. Basic Categories that we provided.  

We provide some Basic Category like:
- > works
- > chores
- > free




---------------------











 






