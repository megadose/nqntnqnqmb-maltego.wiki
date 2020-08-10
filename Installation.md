Welcome to the  nqntnqnqmb-maltego wiki installation!
## 💡 Prerequisite
[Python 3](https://www.python.org/downloads/)  
[nqntnqnqmb](https://github.com/megadose/nqntnqnqmb)
# First step import the custom enties  
![](https://raw.githubusercontent.com/megadose/holehe-maltego/master/installation-image/1.png) 
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/11.png)
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/12.png)
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/13.png)
# Second install the transforms  
![](https://raw.githubusercontent.com/megadose/holehe-maltego/master/installation-image/5.png)
### Transforms for get all employees  
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/1.png)
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/2.png)
### Transforms for search a company on linkedin  
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/3.png)
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/4.png)
### Transforms for extract company from a linkedin profile  
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/5.png)
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/6.png)
### Transforms for extract the contacts from a linkedin profile  
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/7.png)
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/8.png)
### Transforms for search linkedin profile from a full name  
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/9.png)
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/10.png)
# Third step config config.json  
You just have to put the li_at and JSESSIONID cookies in the config.json file.   
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb/master/cookies.png)  
If you want to do automatic account rotations, simply add the cookies like this  
```json
[{
  "li_at": "1st account",
  "JSESSIONID": "1st account"
},
{
  "li_at": "2nd account",
  "JSESSIONID": "2nd account"
}]
```

# Enjoy
![](https://raw.githubusercontent.com/megadose/nqntnqnqmb-maltego/master/pictures/demo.gif)