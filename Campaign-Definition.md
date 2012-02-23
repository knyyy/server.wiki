<a name="top" />

* <a href="#about">About</a>
* <a href="#definition">Definition</a>
    * <a href="#campaign">Campaign</a>
    * <a href="#surveyItem">Survey Item</a>
        * <a href="#message">Message</a>
        * <a href="#prompt">Prompt</a>
        * <a href="#repeatableSet">Repeatable Set</a>
    * <a href="#condition">Condition</a>
* <a href="#example">Example</a>
* <a href="#notes">Notes</a>

# <a name="about">About</a>

A campaign is a set of surveys. It is a high-level description of the overall data being collected. An example of a campaign would be a "Sleep Campaign" where someone is collecting information about users' sleep patterns. Another example would be of an "Exercise Campaign" where someone is collecting information about how frequently and/or intensely someone exercises.

A survey is a collection of survey items, which can either be a message, prompt, or repeatable set. It is a finer-grained assessment of a user regarding a specific event. In our "Sleep Campaign", an example survey could be the "Lay Down" survey that attempts to asses information about when a user laid down the night before, how long it took them to go to sleep, and/or what they did between laying down and going to sleep. In our "Exercise Campaign", an example survey could be the "Workout" survey that should be taken immediately after a workout, and would judge how long the workout took and/or what kind of exercises were performed.

A prompt is a single, specific inquiry about a user. A prompt is the finest-grained concept in the ohmage system and is used to determine a specific piece of information, the collection of which should fulfill the requirements of a survey, which, in turn, should fulfill the requirements of a campaign. Each prompt must have a specific type which defines how it is displayed to the user, what kind of data it collects, and how it is exported to be analyzed later. Example prompts from the "Lay Down" survey would be "What time do you remember laying down?" that would allow the user to input a specific time or "Select activities that you performed between laying down and going to sleep?" that would allow a user to choose between a series of predetermined activities and/or allow them to enter their own choices. Example prompts from the "Workout" survey would be "How long did the exercise last in minutes?" that would allow the user to enter a numeric value or "How did you feel after the workout?" that would allow the user to enter free-form text about their feelings after the workout. Prompts may be configured to be skippable, meaning that the user may skip the prompt and continue the survey.

A message is a brief chunk of text that is displayed to the user before a prompt. While messages can appear before other messages and/or after all prompts, it is discouraged to do so. There is a specific mechanism for displaying a message, such as a "Thank you" message, at the end of a survey and a series of messages may degrade the user experience.

A repeatable set is a collection of survey items and should be used when a series of prompts, with or without messages, may be displayed repeatedly. The last prompt in the series is the "escape" prompt which will determine if the set should be repeated again or should be terminated.

Any survey item may be hidden or "not displayed", if its condition is not met. Conditions are checked just before the survey item is displayed, and, if it is not satisfied, the survey item will not be displayed to the user. There are special response values for survey items that are skipped or not displayed, which is detailed below.

***
# <a name="definition">Definition</a>
***

## <a name="campaign">Campaign</a>
A campaign is defined as the following:
<table border="1">
  <tr>
    <td>campaignUrn</td>
    <td>Required. Every campaign in the system must have a unique URN, and it is best practice to name this in such a way that it can easily be traced back to the creator, for example: "urn:name:last_name:first_name:reason_for_campaign:version"</td>
  </tr>
  <tr>
    <td>campaignName</td>
    <td>Required. A name to be displayed to the user for this campaign.</td>
  </tr>
  <tr>
    <td>surveys</td>
    <td>This is a list of surveys where each survey is defined below. For XML, each survey must be surrounded by survey tags.
      <table border="1">
        <tr>
          <td>id</td>
          <td>A unique identifier for this survey.</td>
        </tr>
        <tr>
          <td>title</td>
          <td>A name for the survey to be displayed to the user.</td>
        </tr>
        <tr>
          <td>description</td>
          <td>A user-friendly description of the survey.</td>
        </tr>
        <tr>
          <td>introText</td>
          <td>The text to be displayed when a survey is started.</td>
        </tr>
        <tr>
          <td>submitText</td>
          <td>The text to be displayed on the submit screen once a survey has been completed.</td>
        </tr>
        <tr>
          <td>showSummary</td>
          <td>A boolean value indicating whether or not to show the summary screen.</td>
        </tr>
        <tr>
          <td>summaryText</td>
          <td>The text to be displayed at the top of the summary screen.</td>
        </tr>
        <tr>
          <td>anytime</td>
          <td>A boolean value indicating whether or not the survey may be taken at any time. If false, the survey may only be taken when a trigger has fired indicating that the user may now take the survey.</td>
        </tr>
        <tr>
          <td>contentList</td>
          <td>A list of <a href="#surveyItem">survey items</a>.</td>
        </tr></table></td></tr></table>

## <a name="surveyItem">Survey Item</a>
A survey item can be any of the following.

### <a name="message">Message</a>
<table border="1">
  <tr>
    <td>id</td>
    <td>A unique identifier for this message.</td>
  </tr>
  <tr>
    <td>messageText</td>
    <td>The text to be displayed to the user.</td>
  </tr>
  <tr>
    <td>condition</td>
    <td>The <a href="#condition">condition</a> which determines if the message is displayed or not.</td>
  </tr>
</table>

### <a name="prompt">Prompt</a>
<table>
  <tr>
    <td>id</td>
    <td>A unique identifier for the prompt.</td>
  </tr>
  <tr>
    <td>displayLabel</td>
    <td>The user-friendly name of this prompt used in visualizations.</td>
  </tr>
  <tr>
    <td>promptText</td>
    <td>The text to display to the user when prompting them to respond.</td>
  </tr>
  <tr>
    <td>abbreviatedText</td>
    <td>An abbreviated version of the prompt text for use in situations where space is limited or for display purposes.</td>
  </tr>
  <tr>
    <td>explanationText</td>
    <td>A deeper explanation of the prompt text for further explanation. This would usually appear in a "Help" or "More information" dialog.</td>
  </tr>
  <tr>
    <td>promptType</td>
    <td>One of the <a href="#promptTypes">prompt types</a>.</td>
  </tr>
  <tr>
    <td>default</td>
    <td>The default value for this prompt. This is type-dependent.</td>
  </tr>
  <tr>
    <td>condition</td>
    <td>The <a href="#condition">condition</a> which determines if the prompt is displayed or not.</td>
  </tr>
  <tr>
    <td>skippable</td>
    <td>A boolean representing whether or not the prompt may be skipped.</td>
  </tr>
  <tr>
    <td>skipLabel</td>
    <td>If skippable, this is the text of the button to use to skip the label.</td>
  </tr>
  <tr>
    <td>properties</td>
    <td>A list of key, label, and, optionally, value trios that define type-specific properties.</td>
  </tr>
</table>

#### <a name="promptTypes">Prompt Types</a>
<table border="1">
  <tr><b>
    <td>Type name</td>
    <td>Description</td>
    <td>Output Format</td>
    <td>Properties</td>
    <td>Default</td></b>
  </tr>
  <tr>
    <td>timestamp</td>
    <td>A moment in time by a user down to the second granularity.</td>
    <td>An ISO-8601 timestamp.</td>
    <td>None.</td>
    <td>Not allowed.</td>
  </tr>
  <tr>
    <td>number</td>
    <td>A whole number.</td>
    <td>A long value.</td>
    <td>
      <table>
        <tr>
          <td>Key</td>
          <td>Label</td>
        <tr>
        <tr>
          <td>min</td>
          <td>The minimum value allowed for the prompt's response.</td>
        <tr>
        <tr>
          <td>max</td>
          <td>The maximum value allowed for the prompt's response.</td>
        <tr>
      </table></td>
    <td>Any whole number that is greater than or equal to the min and less than or equal to the max.</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

### <a name="repeatableSet">Repeatable Set</a>
<table border="1">
  <tr>
    <td>id</td>
    <td>A unique identifier for the repeatable set.</td>
  </tr>
  <tr>
    <td>terminationQuestion</td>
    <td>The text to be displayed to the user to allow them to choose to repeat the set.</td>
  </tr>
  <tr>
    <td>terminationTrueLabel</td>
    <td>The text indicating that the user does not wish to repeat the set.</td>
  </tr>
  <tr>
    <td>terminationFalseLabel</td>
    <td>The text indicating that the user does wish to repeat the set.</td>
  </tr>
  <tr>
    <td>terminationSkipEnabled</td>
    <td>This determines whether or not the skip button will be shown on the termination prompt.</td>
  </tr>
  <tr>
    <td>terminationSkipLabel</td>
    <td>The text for the termination button if it is enabled.</td>
  </tr>
  <tr>
    <td>condition</td>
    <td>The <a href="#condition">condition</a> which determines if the repeatable set is displayed or not.</td>
  </tr>
  <tr>
    <td>prompts</td>
    <td>A collection of <a href="#surveyItem">survey items</a>, except repeatable sets because there cannot be repeatable sets of repeatable sets.</td>
  </tr>
</table>

## <a name="condition">Condition</a>
A condition is a defined by the following grammar:

***
# <a name="example">Example</a>
***

***
# <a name="notes">Notes</a>
***

There are a few special consideration which are detailed below:
* While this specification is not bound by any language or format, we currently only support an XML schema. This means that each item in the definition must be the tag name and its value must be the value of that tag. <a href="#example">examples</a> should best illustrate this.
* No two surveys or prompts may have the same identifier, even if the two prompts are part of separate surveys. This includes a prompt and survey with the same ID, as well.
* Identifiers may contain only alphanumeric characters, underscores "_", and dashes "-".