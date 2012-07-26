# MongoDB Experiments

To try, ssh into `buzzer.ohmage.org` (with e.g. localadmin) and start mongo console by typing `mongo` in the terminal.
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

### Which day of the week was a response

	//count hour of the day
	db.responses.mapReduce(
		function(){
			if(!this["context_utc_timestamp"][0]) return
			var days = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"];
			emit(days[this["context_utc_timestamp"][0].getDay()], {count: 1})
		}, function(state, values){
			var result = {count: 0};
			values.forEach(function(value) {
				result.count += value.count;
			});
			return result;
		}, {out: { inline : 1}}
	);

### Counting unique words (for use in wordcloud)

	db.responses.mapReduce(
		function(){
			if(!this["prompt_id_WhySnack"]) return;
			var re = new RegExp("[\\\\\f\t\n.,;:'<>/]+", "g");
			var words = this["prompt_id_WhySnack"].toLowerCase().replace(re, " ").split(" ");
			words.forEach(function(word) {
				if(word.length > 2){
					emit(word, 1);
				}
			});
		}, function(word, values){
			var count = 0;
			values.forEach(function(value) {
				count += value
			});
			return count;
		}, {out: "wordcount" }
	);
	db.wordcount.find().sort({"value":-1})

### Getting the first and last response date for every class

    db.responses.mapReduce(
        function(){
            if(!this.context_location_timestamp) return;
            var mydate = this.context_location_timestamp[0];
            emit(this.campaign, {min: mydate, max: mydate})
        }, function(key, values){
            var result = {min:9999999999999, max:0};
            values.forEach(function(value) {
                result.min = result.min < value.min ? result.min : value.min;
                result.max = result.max > value.max ? result.max : value.max;
            });
            return result;
        }, {out: { inline : 1}}
    );