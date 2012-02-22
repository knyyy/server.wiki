<a name="top" />

* <a href="#about">About</a>
* <a href="#definition">Definition</a>
* <a href="#example">Example</a>
* <a href="#notes">Notes</a>

***
# <a name="about">About</a>
***

A campaign is the terminology used to define a set of surveys. A survey is a collection prompts. A prompt is a single inquiry about a user. Prompts have types which define how they are displayed to a user, what kind of data they collect, and how they are exported. Surveys may also contain repeatable sets, which is a series of prompts that may be repeated within a single survey. Surveys may also contain messages, which are brief pieces of text that do not illicit a response from the user.

A campaign is the main component of our system and the coarsest level of granularity with regards to data collection for a specific purpose. A campaign defines, generally, the overall reason for collecting the data. Surveys are responsible for capturing a moment's worth of information which is composed of a series of directed prompts, which each collect a very specific piece of information.

An example campaign would be a sleep campaign. This overall goal of this study would be to assess someone's sleep habits. This could consist of two surveys, one to be taken in the evening to assess when a user laid down to go to bed and the actions they performed just before laying down and another to be taken in the morning when a user woke. Some example prompts from this survey could be, "What was the most recent activity you performed before laying down?" or "Do you plan on going to sleep right away?". Some example prompts for the morning survey could be, "How long did it take you to fall asleep?" or "How would you rate the quality of your sleep?"

***
# <a name="definition">Definition</a>
***

<a name="campaign">Campaign</a>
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
          <td>A series of messages, prompts, and repeatable sets.<br />
            A message is defined as:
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
            </table><br />
            A prompt is defined as follows:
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
            </table><br />
            A repeatable set is defined as follows:
            <table border="1">
              <tr>
                <td>A</td>
                <td>B</td></tr></table></td></tr></table></td></tr></table>

<a name="condition">Condition</a>
<a name="promptTypes">Prompt Types</a>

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