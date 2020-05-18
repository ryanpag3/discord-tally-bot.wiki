## Create A Tally
Create a tally that has a specified name and description. A name is a unique identifier that is used to increase or decrease the tally's count. Tally counts can be positive or negative.
```
!tb create [name] [description]
```
![image](gifs/create-tally.gif)

## Increase Tally
Tallies can be increased by one or by a configured amount.
```
# bump a tally by one
!tb bump [name]

# bump a tally by an amount
!tb bump [name] [amount]
```
![image](gifs/bump-tally.gif)

## Decrease Tally
Tallies can be decreased by one or by a configured amount.
```
# bump a tally by one
!tb dump [name]

# bump a tally by an amount
!tb dump [name] [amount]
```
![image](gifs/dump-tally.gif)

## Set a Tally's Count
Set a tally's amount to be a specific number.
```
!tb set [name] [count]
```
![image](gifs/set-tally.gif)

## Show All Tallies
List all the tallies created in the channel. Alternatively display all globally scoped tallies, if any.
```
!tb show
```
![image](gifs/show-tallies.gif)

## Get Tally Details
You can print out the information for a specified tally.
```
!tb get [name]
```
![image](gifs/get-tally.gif)

## Delete a Tally
Delete a tally. This is **not** reversable, but it's quite easy to just recreate and set a tally manually if you accidentally delete one.
```
!tb delete [name]

!tb rm [name]
```
![image](gifs/delete-tally.gif)

## Delete all Tallies
Delete all channel or global tallies.
```
!tb delete-all
```
![image](gifs/delete-all-tallies.gif)

## Reset a Tally
Reset a Tally to 0.
```
!tb empty [name]
```
![image](gifs/reset-tally.gif)


## Reset All Tallies
Reset all tallies to 0.
```
!tb empty-all
```
![image](gifs/reset-all-tallies.gif)

## Toggle Tally Reactions
**Disabled by default.** It allows you to have Tally Bot set up and down arrows on each tally action.
```
!tb tally-reactions true

!tb tally-reactions false
```
![image](gifs/toggle-tally-reactions.gif)