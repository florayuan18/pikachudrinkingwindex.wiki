# FRQ 2
[Light Sequence](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/java/com/example/sping_portfolio/controllers/CrystalFRQ/CrystalLightSequence.java)

## Key Points
* Objects
* Wrapper Classes 
```
    private Double distance;
```
* Void Methods
```
    public void display()
    {
        System.out.println(seq);
    }
```
* Establishing Parameters
```
  public Double distCalc(int xDist, int yDist)
    {
        distance = (Double) Math.sqrt(Math.pow(xDist, 2) + Math.pow(yDist, 2));
        return(distance);
    }
```

# FRQ 3
[Dinner](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/java/com/example/sping_portfolio/controllers/CrystalFRQ/CrystalDinner.java)

## Key Points
* Boolean Expressions
```
   public CrystalDinner(Boolean rsvp, int selection){
        this.rsvp = rsvp;
        this.selection = selection;
    }
```
* if-else Statements
```
   public String attendance(){
        if (rsvp == true) {
            return "Attending";
        }
        else {
            return  "Not attending";
        }
    }
```
* Switch Statements
```
    public String food() {
        switch (selection) {
            case 1:
                return "chocolate";
            case 2:
                return "vanilla";
            case 3:
                return "strawberry";
            default:
                return "caramel";
        }
    }
```

# FRQ 4
[Streak](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/java/com/example/sping_portfolio/controllers/CrystalFRQ/CrystalLength.java)

## Key Points
* Enhanced For Loop
```
 for (int i = 0; i < str.length(); i++) {
            if (str.charAt(i) != previousChar) {
                currentStreak = "";
            }
```
* Comparing Characters
```
 currentStreak += str.charAt(i);
            if (currentStreak.length() > largestStreak.length()) {
                largestStreak = currentStreak;
            }
            previousChar = str.charAt(i);
```

[Dice Game](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/java/com/example/sping_portfolio/controllers/CrystalFRQ/CrystalDiceGame.java)

## Key Points
* Enhanced For Loop
```
       for (int i =0; i < playerA.length; i++) {
```
* Comparing Integers with if-else Statements
```
            if(playerA[i] == playerB[i]) {
                playerAScore = playerAScore + 3;
                playerBScore = playerBScore + 3;
            }
            else if (playerA[i] > playerB[i]) {
                playerAScore = playerAScore + 5;
            }
            else if (playerB[i] > playerA[i]) {
                playerBScore = playerBScore + 5;
            }
            if(playerAScore >= 50 || playerBScore >= 50) {
                break;
            }
```
* Math Function
```
            playerA[i] = (int) ((Math.random() * 6) + 1);
            playerB[i] = (int) ((Math.random() * 6) + 1);
```

# FRQ 5
[Invitation](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/java/com/example/sping_portfolio/controllers/CrystalFRQ/CrystalInvitation.java)

## Key Points
* Class
```
public class CrystalInvitation {
```
* Methods
```
  public String updateAddress(String newAddress){
        this.address = newAddress;
        return address;
    }
```
* This Keyword
```
 public CrystalInvitation(String address){
        this.address = address;
    }
```

[Password Generator](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/java/com/example/sping_portfolio/controllers/CrystalFRQ/CrystalPassword.java)

## Key Points
* Static Variables
```
    private static int passwordsGenerated = 0;
    private static Random random = new Random();
```
* Overloaded Constructor
```
   public CrystalPassword(int length,String prefix) {
        this.prefix = prefix;
        this.length = length;
    }
```

# FRQ 6
[Payroll](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/java/com/example/sping_portfolio/controllers/CrystalFRQ/CrystalPayroll.java)

## Key Points
* Arrays
```
        itemsSold = new int[] {48, 50, 37, 62, 38, 70, 55, 37, 64, 60};
```
* Enhanced For Loop for Arrays
```
        for (int i = 1; i < itemsSold.length; i++) {
            sumOfItemsSold += itemsSold[i];
```
* Developing Algorithms Using Arrays
```
        for (int i = 1; i < itemsSold.length; i++) {
            sumOfItemsSold += itemsSold[i];

            if(itemsSold[i] > highest)
                highest = itemsSold[i];

            if(itemsSold[i] < lowest)
                lowest = itemsSold[i];
        }
```

# FRQ 7
[Username](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/java/com/example/sping_portfolio/controllers/CrystalFRQ/CrystalUser.java)

## Key Points
* ArrayLists
```
    private ArrayList<String> possibleNames;
```
* Searching
```
    public void setAvailableUserNames(String[] usedNames) {
        for (int i = possibleNames.size() - 1; i >= 0; i--) {
            if (isUsed(possibleNames.get(i), usedNames))
            {
                possibleNames.remove(i);
            }
        }
    }
```

# FRQ 8
[Plot](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/java/com/example/sping_portfolio/controllers/CrystalFRQ/CrystalPlotMain.java)

## Key Points
* 2D Arrays
```
       CrystalPlot p1 = new CrystalPlot("corn",20);
        CrystalPlot p2 = new CrystalPlot("corn",30);
        CrystalPlot p3 = new CrystalPlot("peas",10);
        CrystalPlot p4 = new CrystalPlot("peas",30);
        CrystalPlot p5 = new CrystalPlot("corn",40);
        CrystalPlot p6 = new CrystalPlot("corn",62);
        CrystalPlot p7 = new CrystalPlot("wheat",10);
        CrystalPlot p8 = new CrystalPlot("corn",50);
        CrystalPlot p9 = new CrystalPlot("rice",30);
        CrystalPlot p10 = new CrystalPlot("corn",55);
        CrystalPlot p11 = new CrystalPlot("corn",30);
        CrystalPlot p12 = new CrystalPlot("peas",30);
        CrystalPlot[][] plots = {{p1,p2,p3},
                {p4,p5,p6},
                {p7,p8,p9},
                {p10,p11,p12}};
```

# FRQ 9
[Book](https://github.com/florayuan18/pikachudrinkingwindex/tree/master/src/main/java/com/example/sping_portfolio/controllers/CrystalFRQ/FRQ_9)

## Key Points
* Super Keyword
```
    public void printBookInfo(){
        System.out.println(super.getTitle() + ", written by " + super.getAuthor() + " and illustrated by " + illustrator);
    }
```
* Inheritance
```
public class CrystalPictureBook extends CrystalBook {
```
* toString Method
```
    public String toString(){
      String thestring = name + " the " + species + " is a " + food;
      return thestring;
```

# FRQ 10
[GCF and Reducing Fraction](https://github.com/florayuan18/pikachudrinkingwindex/blob/master/src/main/java/com/example/sping_portfolio/controllers/CrystalFRQ/CrystalNumberSystem.java)

## Key Points
* Recursion
```
     if (a < b){
        large = b;
        small = a;
      }
      else {
        large = a;
        small = b;
      }
```
* Searching
```
     if (a < b){
        large = b;
        small = a;
      }
      else {
        large = a;
        small = b;
      }

      if (large % small == 0) {
        gcf = b;
        return gcf;
        
      }
      else {
        while (large % small != 0) {
          gcf = large % small;
          large = small;
          small = gcf;
        }
        return gcf;
```