# MongoDB Experiments

SSH into buzzer.ohmage.org and start mongo console by typing `mongo` in the terminal.
We imported some snack data:

    use snack;
    db.responses.find();
    db.responses.count();

## Map Reduce
Some simple examples of map reduce jobs:

### Counting single choice categories

	db.responses.mapReduce(
		function(){
			emit(this["survey_privacy_state"], {count: 1})
		}, function(state, values){
			var result = {count: 0};
			values.forEach(function(value) {
				result.count += value.count;
			});
			return result;
		}, {out: { inline : 1}}
	);