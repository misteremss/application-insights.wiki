<article class="col-sm-10 mb-5">
                <h1 id="monitor-an-application-with-autoinstrumentation">Monitor an application with autoinstrumentation</h1>
<p>In this exercise, you create an Azure App Service web app with Application Insights enabled, configure autoinstrumentation without modifying code, create and deploy a Blazor application, and then view application metrics and error data in Application Insights. Implementing comprehensive application monitoring and observability, without having to make changes to your code, makes deployments and migrations simpler.</p>
<p>Tasks performed in this exercise:</p>
<ul>
<li>Create a web app resource with Application Insights enabled</li>
<li>Configure instrumentation for the web app.</li>
<li>Create a new Blazor app and deploy it to the web app resource.</li>
<li>View application activity in Application Insights</li>
<li>Clean up resources</li>
</ul>
<p>This exercise takes approximately <strong>20</strong> minutes to complete.</p>
<h2 id="create-resources-in-azure">Create resources in Azure</h2>
<ol>
<li>
<p>In your browser navigate to the Azure portal <a href="https://portal.azure.com">https://portal.azure.com</a>; signing in with your Azure credentials if prompted.</p>
</li>
<li>
<p>Select the <strong>+ Create a resource</strong> located in the <strong>Azure Services</strong> heading near the top of the homepage.</p>
</li>
<li>
<p>In the <strong>Search the Marketplace</strong> search bar, enter <em>web app</em> and press <strong>enter</strong> to start searching.</p>
</li>
<li>
<p>In the Web App tile, select the <strong>Create</strong> drop-down and then select <strong>Web App</strong>.</p>
<p><a href="/mslearn-azure-developer/instructions/azure-app-insights/media/create-web-app-tile.png" target="_blank"><img src="/mslearn-azure-developer/instructions/azure-app-insights/media/create-web-app-tile.png" alt="Screenshot of the Web App tile."></a></p>
</li>
</ol>
<p>Selecting <strong>Create</strong> will open a template with a few tabs to fill out with information about your deployment. The following steps walk you through what changes to make in the relevant tabs.</p>
<ol>
<li>
<p>Fill out the <strong>Basics</strong> tab with the information in the following table:</p>
<table>
<thead>
<tr>
<th>Setting</th>
<th>Action</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Subscription</strong></td>
<td>Retain the default value.</td>
</tr>
<tr>
<td><strong>Resource group</strong></td>
<td>Select Create new, enter <code>rg-WebApp</code>, and then select OK. You can also select an existing resource group if you prefer.</td>
</tr>
<tr>
<td><strong>Name</strong></td>
<td>Enter a unique name, for example <strong>YOUR-INITIALS-monitorapp</strong>. Replace <strong>YOUR-INITIALS</strong> with your initials, or some other value. The name needs to be unique, so it may require a few changes.</td>
</tr>
<tr>
<td>Slider under <strong>Name</strong> setting</td>
<td>Select the slider to turn it off. This slider only appears in some Azure configurations.</td>
</tr>
<tr>
<td><strong>Publish</strong></td>
<td>Select the <strong>Code</strong> option.</td>
</tr>
<tr>
<td><strong>Runtime stack</strong></td>
<td>Select <strong>.NET 8 (LTS)</strong> in the drop-down menu.</td>
</tr>
<tr>
<td><strong>Operating System</strong></td>
<td>Select <strong>Windows</strong>.</td>
</tr>
<tr>
<td><strong>Region</strong></td>
<td>Retain the default selection, or choose a region near you.</td>
</tr>
<tr>
<td><strong>Windows Plan</strong></td>
<td>Retain the default selection.</td>
</tr>
<tr>
<td><strong>Pricing plan</strong></td>
<td>Select the drop-down and choose the <strong>Free F1</strong> plan.</td>
</tr>
</tbody>
</table>
</li>
<li>
<p>Select, or navigate to, the <strong>Monitor + secure</strong> tab, and enter the information in the following table:</p>
<table>
<thead>
<tr>
<th>Setting</th>
<th>Action</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Enable Application Insights</strong></td>
<td>Select <strong>Yes</strong>.</td>
</tr>
<tr>
<td><strong>Application Insights</strong></td>
<td>Select <strong>Create new</strong> and a dialog box will appear. Enter <code>autoinstrument-insights</code> in the <strong>Name</strong> field of the dialog box. Then select <strong>OK</strong> to accept the name.</td>
</tr>
<tr>
<td><strong>Workspace</strong></td>
<td>Enter <code>Workspace</code> if the field isn't already filled in and locked.</td>
</tr>
</tbody>
</table>
</li>
<li>
<p>Select <strong>Review + create</strong> and review the details of your deployment. Then select <strong>Create</strong> to create the resources.</p>
</li>
</ol>
<p>It will take a few minutes for the deployment to complete. When it's finished, select the <strong>Go to resource</strong> button.</p>
<h3 id="configure-instrumentation-settings">Configure instrumentation settings</h3>
<p>To enable monitoring without changes to your code, you need to configure the instrumentation for your app at the service level.</p>
<ol>
<li>
<p>In the left-navigation menu expand <strong>Monitoring</strong> and select <strong>Application Insights</strong>.</p>
</li>
<li>
<p>Locate the <strong>Instrument your application</strong> section and select <strong>.NET Core</strong>.</p>
</li>
<li>
<p>Select <strong>Recommended</strong> in the <strong>Collection level</strong> section.</p>
</li>
<li>
<p>Select <strong>Apply</strong> and then confirm the changes.</p>
</li>
<li>
<p>In the left-navigation menu, select <strong>Overview</strong>.</p>
</li>
</ol>
<h2 id="create-and-deploy-a-blazor-app">Create and deploy a Blazor app</h2>
<p>In this section of the exercise you create a Blazor app in the Cloud Shell and deploy it to the web app you created. All of the steps in this section are performed in the Cloud Shell.</p>
<ol>
<li>
<p>Use the <strong>[&gt;_]</strong> button to the right of the search bar at the top of the page to create a new cloud shell in the Azure portal, selecting a <em><strong>Bash</strong></em> environment. The cloud shell provides a command line interface in a pane at the bottom of the Azure portal. If you are prompted to select a storage account to persist your files, select <strong>No storage account required</strong>, your subscription, and then select <strong>Apply</strong>.</p>
<blockquote>
<p><strong>Note</strong>: If you have previously created a cloud shell that uses a <em>PowerShell</em> environment, switch it to <em><strong>Bash</strong></em>.</p>
</blockquote>
</li>
<li>
<p>Run the following commands to create a directory for the Blazor app and change into the directory.</p>
<div class="code-header mt-3 mb-0 bg-light d-flex justify-content-between border"><span class="mx-2 text-muted text-capitalize font-weight-light">code</span><button class="m-0 btn btn-code btn-sm btn-light codeBtn rounded-0 border-left text-muted font-weight-light" data-clipboard-target="#codeBlock0" type="button"><i class="fa fa-files-o mr-2" aria-hidden="true"></i>Copy</button></div><pre id="codeBlock0" class="mt-0"><code class="hljs bash">mkdir blazor
<span class="hljs-built_in">cd</span> blazor
</code></pre></li>
<li>
<p>Run the following command to create a new Blazor app in the folder.</p>
<div class="code-header mt-3 mb-0 bg-light d-flex justify-content-between border"><span class="mx-2 text-muted text-capitalize font-weight-light">code</span><button class="m-0 btn btn-code btn-sm btn-light codeBtn rounded-0 border-left text-muted font-weight-light" data-clipboard-target="#codeBlock1" type="button"><i class="fa fa-files-o mr-2" aria-hidden="true"></i>Copy</button></div><pre id="codeBlock1" class="mt-0"><code class="hljs coffeescript">dotnet <span class="hljs-keyword">new</span> blazor
</code></pre></li>
<li>
<p>Run the following command to build the application to ensure there were no issues during creation.</p>
<div class="code-header mt-3 mb-0 bg-light d-flex justify-content-between border"><span class="mx-2 text-muted text-capitalize font-weight-light">code</span><button class="m-0 btn btn-code btn-sm btn-light codeBtn rounded-0 border-left text-muted font-weight-light" data-clipboard-target="#codeBlock2" type="button"><i class="fa fa-files-o mr-2" aria-hidden="true"></i>Copy</button></div><pre id="codeBlock2" class="mt-0"><code class="hljs nginx"><span class="hljs-attribute">dotnet</span> build
</code></pre></li>
</ol>
<h3 id="deploy-the-app-to-app-service">Deploy the app to App Service</h3>
<p>To deploy the app you first need to publish it with the <strong>dotnet publish</strong> command, and then create a <em>.zip</em> file for deployment.</p>
<ol>
<li>
<p>Run the following command to publish the app into a <em>publish</em> directory.</p>
<div class="code-header mt-3 mb-0 bg-light d-flex justify-content-between border"><span class="mx-2 text-muted text-capitalize font-weight-light">code</span><button class="m-0 btn btn-code btn-sm btn-light codeBtn rounded-0 border-left text-muted font-weight-light" data-clipboard-target="#codeBlock3" type="button"><i class="fa fa-files-o mr-2" aria-hidden="true"></i>Copy</button></div><pre id="codeBlock3" class="mt-0"><code class="hljs nginx"><span class="hljs-attribute">dotnet</span> publish -c Release -o ./publish
</code></pre></li>
<li>
<p>Run the following commands to create a <em>.zip</em> file of the published app. The <em>.zip</em> file will be located in the root directory of the application.</p>
<div class="code-header mt-3 mb-0 bg-light d-flex justify-content-between border"><span class="mx-2 text-muted text-capitalize font-weight-light">code</span><button class="m-0 btn btn-code btn-sm btn-light codeBtn rounded-0 border-left text-muted font-weight-light" data-clipboard-target="#codeBlock4" type="button"><i class="fa fa-files-o mr-2" aria-hidden="true"></i>Copy</button></div><pre id="codeBlock4" class="mt-0"><code class="hljs bash"><span class="hljs-built_in">cd</span> publish
zip -r ../app.zip .
<span class="hljs-built_in">cd</span> ..
</code></pre></li>
<li>
<p>Run the following command to deploy the app to App Service. Replace <strong>YOUR-WEB-APP-NAME</strong> AND <strong>YOUR-RESOURCE-GROUP</strong> with the values you used when creating the App Service resources earlier in the exercise.</p>
<div class="code-header mt-3 mb-0 bg-light d-flex justify-content-between border"><span class="mx-2 text-muted text-capitalize font-weight-light">code</span><button class="m-0 btn btn-code btn-sm btn-light codeBtn rounded-0 border-left text-muted font-weight-light" data-clipboard-target="#codeBlock5" type="button"><i class="fa fa-files-o mr-2" aria-hidden="true"></i>Copy</button></div><pre id="codeBlock5" class="mt-0"><code class="hljs sql">az webapp deploy <span class="hljs-comment">--name YOUR-WEB-APP-NAME \</span>
    <span class="hljs-comment">--resource-group YOUR-RESOURCE-GROUP \</span>
    <span class="hljs-comment">--src-path ./app.zip</span>
</code></pre></li>
<li>
<p>When the deployment is completed, select the link in the <strong>Default domain</strong> field located in the <strong>Essentials</strong> section to open the app in a new tab in your browser.</p>
</li>
</ol>
<p>Now it's time to view some basic application metrics in Application Insights. Don't close this tab, you'll use it in the rest of the exercise.</p>
<h2 id="view-metrics-in-application-insights">View metrics in Application Insights</h2>
<p>Return the tab with the Azure Portal and navigate to the Application Insights resource you created earlier. The <strong>Overview</strong> tab displays some basic charts:</p>
<ul>
<li>Failed requests</li>
<li>Server response time</li>
<li>Server requests</li>
<li>Availability</li>
</ul>
<p>In this section you will perform some actions in the web app and then return to this page to view the activity. The activity reporting is delayed, so it may take a few minutes for it to appear in the charts.</p>
<p>Perform the following steps in the web app.</p>
<ol>
<li>
<p>Navigate between the <strong>Home</strong>, <strong>+ Counter</strong>, and <strong>Weather</strong> navigation options in the menu of the web app.</p>
</li>
<li>
<p>Refresh the web page several times to generate <strong>Server response time</strong> and <strong>Server requests</strong> data.</p>
</li>
<li>
<p>To create some errors, select the <strong>Home</strong> button and then append the URL with <strong>/failures</strong>. This route doesn't exist in the web app and will generate an error. Refresh the page several times to generate error data.</p>
</li>
<li>
<p>Return to the tab where Application Insights is running, and wait a minute or two for the information to appear in the charts.</p>
</li>
<li>
<p>In the left-navigation expand the <strong>Investigate</strong> section and select <strong>Failures</strong>. It displays the failed request count along with more detailed information about the response codes for the failures.</p>
</li>
</ol>
<p>Explore other reporting options to get an idea of what other types of information is available.</p>
<h2 id="clean-up-resources">Clean up resources</h2>
<p>Now that you finished the exercise, you should delete the cloud resources you created to avoid unnecessary resource usage.</p>
<ol>
<li>In your browser navigate to the Azure portal <a href="https://portal.azure.com">https://portal.azure.com</a>; signing in with your Azure credentials if prompted.</li>
<li>Navigate to the resource group you created and view the contents of the resources used in this exercise.</li>
<li>On the toolbar, select <strong>Delete resource group</strong>.</li>
<li>Enter the resource group name and confirm that you want to delete it.</li>
</ol>
<blockquote>
<p><strong>CAUTION:</strong> Deleting a resource group deletes all resources contained within it. If you chose an existing resource group for this exercise, any existing resources outside the scope of this exercise will also be deleted.</p>
</blockquote>

         