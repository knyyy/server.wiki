# MongoDB Experiments

SSH into buzzer.ohmage.org and start mongo console by typing `mongo` in the terminal.
We imported some snack data:

    use snack;
    db.responses.find();
    db.responses.count();

## Map Reduce
Some simple examples of map reduce jobs:

### Counting single choice categories

