# N8N MCP Vapi
- Integrates many tools easily available in n8n with Vapi Assistant using MCP for a clinic.
- Books appointments, sends emergencies through email, logs user data in airtable, and provides accurate information from google docs about the company and it's services.
- You can check it out by importing `Vapi_Tools.json` into n8n.

## Nodes

![nodes](./screenshots/one_mcp.png)

- Trigger
    - MCP Server
- Tools
    - Google Calendar
    - Google Docs (Get Document)
    - Gmail (Send Message, Draft Email)
    - Airtable
    - Calculator

## Steps
- Go to Airtable and create your base and table to save data.

    ![airtable](./screenshots/create_airtable.png)

- Create a google doc to save company information, guidelines, and policies.

    ![google doc](./screenshots/create_doc.png)

- Go to n8n, attach an `MCP Server Trigger` and attach as many tools as you need for your Vapi Assistant.

    ![all](./screenshots/one_mcp.png)

    - When adding tools don't forget to choose `fromAI` where the AI will hand over the information. For example, in `send a message` i am sending emails to the owner of the Clinic for urgent situations that need attention so only the subject and message are from AI while the recipient is fixed.

        ![send](./screenshots/send_mail.png)

    - For airtable, i felt it was unreliable to let AI decide the appointment status so i created a different tool for each status.

        ![cancelling](./screenshots/cancelling.png)

        ![missed](./screenshots/missed.png)

- Create an mcp tool in Vapi and an assistant which uses the tool to see if the connection is working.

    ![tool](./screenshots/my_tools.png)

    - Test any of the tools, i chose the doc tool.

        ![update doc](./screenshots/warranty.png)

    - Make changes to the assistant and publish before chat.

        ![chat](./screenshots/warranty_response.png)

    - Check the execution of the MCP in n8n.

        ![execution](./screenshots/warranty_execution.png)

- Provide adequate prompt to your Vapi Assistant. Unfortunately at the time of writting, there are problems in attaching an MCP tool to a Vapi Workflow. That is why we are using a simple assistant instead of a workflow as originally intended for this repository.

    ![assistant](./screenshots/natan_clinic_assistant.png)


## Contact
 - LinkedIn: [Natan Asrat](https://linkedin.com/in/natan-asrat)
 - Gmail: nathanyilmaasrat@gmail.com
 - Telegram: [Natan Asrat](https://t.me/fail_your_way_to_success)
 - Youtube: [Natville](https://www.youtube.com/@natvilletutor)