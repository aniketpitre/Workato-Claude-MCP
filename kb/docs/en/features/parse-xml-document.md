---
url: 'https://docs.workato.com/en/features/parse-xml-document.md'
description: >-
  This action converts an XML document into structured output for use in
  recipes, with optional streaming for large payloads.
---

# XML tools by Workato - Parse XML document action

The **Parse XML document** action converts an XML document into structured output for use in subsequent recipe steps. Provide a representative sample to build the output fields, or enable streaming to process large XML documents.

## Input

| Input field | Description |
| --- | --- |
| Enable streaming? | Select **Yes** to process XML payloads up to 200 MB. Workato writes the parsed JSON to file storage and returns it as a reference. Leave the default of **No** to process payloads up to 10 MB and return the output as datapills. Refer to [Handle large XML documents](/en/connectors/xml-tools-workato#handle-large-xml-documents) for more information. |
| Sample XML document | Provide a representative XML sample. Workato uses this sample to build the action's output fields. |
| XML document | Provide the XML data to parse. Workato extracts values and generates datapills for use in subsequent recipe steps. |

## Output

When you set **Enable streaming?** to **No**, the parsed XML data appears as a structured datatree that Workato builds from the **Sample XML document**.

When you set **Enable streaming?** to **Yes**, Workato writes the parsed JSON to file storage and returns it as a reference instead of a datatree.

### XML tag to datapill mapping

Workato maps each XML tag, including the root tag, to an Array datapill and stores the tag's value under a Content datapill. Each array datapill includes List size and List index datapills. Workato groups a tag's attributes in an Attributes datapill inside the tag.

The following XML example contains two contacts:

```xml
<Contacts>
  <Contact id="1">
    <First>Donna</First>
    <Phone>555-0100</Phone>
    <Phone>555-0101</Phone>
  </Contact>
  <Contact id="2">
    <First>Rose</First>
    <Phone>555-0200</Phone>
  </Contact>
</Contacts>
```

Workato generates the following datatree for the contacts:

```shell
. Contacts
  ├── Contact
  |     ├── Attributes
  |     |     └── ID (1)
  |     ├── First
  |     |     ├── Content (Donna)
  |     |     ├── List size
  |     |     └── List index
  |     ├── Phone
  |     |     ├── Content (555-0100)
  |     |     ├── List size
  |     |     └── List index
  |     ├── List size
  |     └── List index
  ├── List size
  └── List index
```

The datatree lists each tag once and shows sample values from the first `Contact` tag. The Contact array contains both contacts at runtime.

### Map the inner list in a Repeat for each step

Workato returns each XML tag as an array. Select a nested list as the **Input list** of a [**Repeat for each**](/en/recipes/repeat-for-each) step from the output of the loop that contains it. Nest one **Repeat for each** step per level of the XML to loop over an inner tag, such as `Phone` inside `Contact`.

Example XML

```xml
<Contacts>
  <Contact id="1">
    <First>Donna</First>
    <Phone>555-0100</Phone>
    <Phone>555-0101</Phone>
  </Contact>
  <Contact id="2">
    <First>Rose</First>
    <Phone>555-0200</Phone>
  </Contact>
</Contacts>
```

Complete the following steps to loop over each phone number for each contact in the [example XML](#xml-tag-to-datapill-mapping):

1. Add a **Repeat for each** step after the **Parse XML document** action.
   
2. Map the Contacts datapill from the **Parse XML document** output to the **Input list** field. Workato returns the root tag as an array with one item.
   
3. Add a second **Repeat for each** step inside the first loop and map the Contact datapill from the first **Repeat for each** output to the **Input list** field. Workato runs the steps in this loop once for each `Contact` tag.
   
4. Add a third **Repeat for each** step inside the second loop and map the Phone datapill from the second **Repeat for each** output to the **Input list** field. Workato runs the steps in this loop once for each `Phone` tag in the current contact.
   
5. Map the Content datapill from the third **Repeat for each** output to a step inside the third loop. This datapill contains the phone number.
   

Map the Content datapill under a tag that appears once, such as `First`, from the second **Repeat for each** output.

## Integrate XML into recipes

The **Parse XML document** action extracts structured data from XML, but some workflows require additional setup to ingest XML from external systems. Workato provides multiple ways to receive and process XML beyond parsing.

---
