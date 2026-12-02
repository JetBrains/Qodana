# Azure Pipelines

<var name="visual-studio-marketplace" value="https://marketplace.visualstudio.com/items?itemName=JetBrains.qodana"/>
<var name="ci-product" value="Azure Pipelines"/>

This guide explains how you can deploy %ci-product% for running the %dotnet% linter in an air-gapped environment. 

## Prerequisites

This guide assumes that the following prerequisites are met: 
- The Azure DevOps Server is deployed and running offline
- The deployed server runs Podman for %product% Docker images
- The Qodana Scan version 2026.2.2 or later is installed on the server from the [Visual Studio Marketplace](%visual-studio-marketplace%) website

<!--The Marketplace extension only adds the Qodana Scan task to Pipelines. On a machine with internet access, that task 
downloads the Qodana CLI and a container image when the job runs. In an air-gapped environment that download can't happen, 
so the CLI and the linters have to be installed on the agent beforehand, from the archive attached to the guide. 
The task is then told to use what's already there, with "Use preinstalled Qodana CLI" and --within-docker=false.
-->

<!-- Should Visual Studio be mentioned here? -->

### Qodana Cloud

<include from="lib_qd.topic" element-id="before-start-qodana-cloud" use-filter="empty"/>

<!--On Azure Pipelines, install the Qodana Scan version 2026.2.2 or later from the [Visual Studio Marketplace](%visual-studio-marketplace%).
-->

### Configure a build agent

Because of the air-gapped environment, the machine used by the build agent to run the Qodana Scan task must be on the same network with the %premlite% instance. 
Before running, the agent has to reach %premlite%. While starting, it connects to that address to authenticate using the project token and upload the report.


<!-- Where should it be configured?-->

To send analysis reports to a right agent, for a build agent, add a user capability such as `qodana = true` 
under **Project settings | Agent pools | (agent) | Capabilities**, and add the line `- qodana -equals true` to the 
demands section of the pipeline.

### Install %product% 

Depending on the operating system of the agent host machine, install %product% as shown below.

<tabs>
    <tab title="Linux">
        <p>Copy the <code>azure-pipelines/qodana-2026.2-linux-x86_64.tar.gz</code> file and extract it, for example:</p>
        <code-block lang="shell">
            sudo tar -xzf qodana-2026.2-linux-x86_64.tar.gz -C /opt 
            sudo chmod -R a+rX /opt/qodana
        </code-block>
        <p>Verify that %product% is running:</p>
        <code-block lang="shell">
            /opt/qodana/cli/qodana --version 
            ls /opt/qodana/dist
        </code-block>  
    </tab>
    <tab title="Windows">
        <p>Copy <code>azure-pipelines/qodana-2026.2-windows-x86_64.zip</code> file and extract it, for example:</p>
            <code-block lang="PowerShell">
                Expand-Archive qodana-2026.2-windows-x86_64.zip -DestinationPath C:\
            </code-block>
        <p>Verify that %product% is running:</p>
        <code-block lang="PowerShell">
            C:\qodana\cli\qodana.exe --version 
            Get-ChildItem C:\qodana\dist
        </code-block>
    </tab>
</tabs>


<!--Any directory readable by the account that runs the agent may be used instead of the one below: extract the archive 
there and change QODANA_ROOT accordingly, in azure-pipelines.yml or on the Variables tab of the classic pipeline. -->

### Install the build tools

Because %product% reuses the environment of the host machine, the agent needs the same build tools that the project uses for building. 

#### %dotnet%

If your agent runs on Microsoft Windows, nothing is required.

For agents running on Linux, install the required version of the SDK using the binary archive as described on the 
[Microsoft website](https://learn.microsoft.com/en-us/dotnet/core/install/linux-scripted-manual). Use `/usr/share/dotnet` i.e. the default 
location on Linux, where %product% expects to find the SDK.

Verify the installation:

```PowerShell
dotnet --list-sdks
```

## Run %product% using %ci-product%

### Create the pipeline

This is a pipeline configuration example: 

```YAML
# Qodana for .NET, running natively on an offline Azure DevOps agent.
#
# Setup instructions: see Qodana-setup.pdf.
# Replace every REPLACE_WITH value below.

# Manual runs: Pipelines > Run pipeline.
# Pull request runs: configured with a branch policy, see the guide.
trigger: none

jobs:
  - job: qodana_dotnet
    displayName: 'Qodana .NET'
    timeoutInMinutes: 60

    pool:
      name: 'REPLACE_WITH_AGENT_POOL'
      demands:
        # On a Windows agent, replace Linux with Windows_NT.
        - Agent.OS -equals Linux
        - Agent.OSArchitecture -equals X64

    variables:
      QODANA_ENDPOINT: 'REPLACE_WITH_QODANA_URL'
      # On a Windows agent, use the Windows paths instead:
      #   QODANA_ROOT: 'C:\qodana'
      #   QODANA_CLI_BINARY: '$(QODANA_ROOT)\cli\qodana.exe'
      #   QODANA_DIST: '$(QODANA_ROOT)\dist\dotnet'
      QODANA_ROOT: '/opt/qodana'
      QODANA_CLI_BINARY: '$(QODANA_ROOT)/cli/qodana'
      QODANA_DIST: '$(QODANA_ROOT)/dist/dotnet'
      # Leave empty for a repository containing a single project.
      # In a monorepo, name the folder and the configuration file:
      #   '--only-directory api --config qodana-dotnet.yaml'
      EXTRA_ARGS: ''
      # The solution to restore before the analysis.
      SOLUTION: 'REPLACE_WITH_SOLUTION.sln'

    steps:
      - checkout: self
        fetchDepth: 0

      # In a pull request build, Azure checks out the merge commit. Qodana must
      # analyse the pull request's own commit, otherwise it reports problems
      # from the target branch as well. Ignored in manual runs.
      - script: git checkout $(System.PullRequest.SourceCommitId)
        condition: eq(variables['Build.Reason'], 'PullRequest')
        displayName: 'Check out the pull request source commit'

      # Checks the installation and puts the Qodana CLI on PATH.
      # On a Windows agent, replace this step with the PowerShell one below.
      - bash: |
          set -eu
          test -x "$QODANA_CLI_BINARY"
          test -d "$QODANA_DIST"
          echo "##vso[task.prependpath]$(dirname "$QODANA_CLI_BINARY")"
        displayName: 'Verify the Qodana installation'

      # - powershell: |
      #     if (-not (Test-Path $env:QODANA_CLI_BINARY)) {
      #       throw "Qodana CLI not found at $env:QODANA_CLI_BINARY"
      #     }
      #     if (-not (Test-Path $env:QODANA_DIST)) {
      #       throw "Qodana linter not found at $env:QODANA_DIST"
      #     }
      #     $cliDir = Split-Path $env:QODANA_CLI_BINARY
      #     Write-Host "##vso[task.prependpath]$cliDir"
      #   displayName: 'Verify the Qodana installation'

      # A solution whose projects use packages.config rather than
      # PackageReference is not restored by dotnet. Replace this step with
      # msbuild -t:restore -p:RestorePackagesConfig=true "$(SOLUTION)", which
      # needs MSBuild 16.5 or newer. If msbuild is on the path of the agent,
      # use it here; otherwise use the MSBuild task instead of this step, with
      # those arguments.
      - script: dotnet restore "$(SOLUTION)"
        displayName: 'Restore NuGet dependencies'

      - task: QodanaScan@2026
        displayName: 'Qodana scan'
        env:
          QODANA_TOKEN: $(QODANA_TOKEN)
          QODANA_ENDPOINT: $(QODANA_ENDPOINT)
          QODANA_DIST: $(QODANA_DIST)
          # Authenticated NuGet feed. Uncomment the lines for your case,
          # together with the matching bootstrap block in qodana.yaml, and add
          # the feed address as a pipeline variable.
          # QODANA_NUGET_URL: $(QODANA_NUGET_URL)
          #
          # (A) Azure Artifacts feed in the same collection:
          # SYSTEM_ACCESSTOKEN: $(System.AccessToken)
          #
          # (B) Any other feed. Add both as secret pipeline variables:
          # QODANA_NUGET_USER: $(QODANA_NUGET_USER)
          # QODANA_NUGET_PASSWORD: $(QODANA_NUGET_PASSWORD)
        inputs:
          # Use the CLI already on the agent instead of downloading one.
          useInstalledCli: true
          # Analyse only the changes when triggered by a pull request.
          # Manual runs always scan the whole project.
          prMode: true
          # Run natively. Without this the task downloads a container image.
          args: '--within-docker=false $(EXTRA_ARGS)'
```
{collapsible="true"}


You can create and configure pipelines using YAML files or the classic editor. 

Each analysis reports to its own Qodana project, so each pipeline needs its own token. The variable name stays the same in every pipeline, because variables are scoped to the pipeline they are defined in.

<tabs>
<tab title="YAML file">
<procedure>
<step>In the root directory of your project, create the <code>azure-pipelines.yml</code> file.</step>
<step>In the Azure DevOps project, navigate to <ui-path>Pipelines | New pipeline | Azure Repos Git</ui-path>, select the repository, and then select <ui-path>Existing Azure Pipelines YAML file</ui-path>, 
and then select the <code>/azure-pipelines.yml</code> file.</step>
<step>In the Azure DevOps project, navigate to <ui-path>Edit | Variables | New variable</ui-path> and create a variable named <code>QODANA_TOKEN</code>. 
This will hold the project token from %premlite% and Keep this value secret selected.</step>
<step><p>In the <code>azure-pipelines.yml</code> file, paste the contents of the pipeline configuration example from above, 
and then replace the following variables as per this table:</p>
<table style="header-column">
<tr>
<td><code>REPLACE_WITH_QODANA_URL</code></td>
<td>The address of your <br/>Qodana Self-Hosted instance</td>
</tr>
<tr>
<td><code>REPLACE_WITH_AGENT_POOL</code></td>
<td>The agent pool name taken from <br/><ui-path>Project settings | Agent pools</ui-path></td>
</tr>
<tr>
<td><code>REPLACE_WITH_SOLUTION.sln</code></td>
<td>Path to the solution file</td>
</tr>
</table>
</step>
</procedure>
<p>Qodana contacts the address when it starts, so it must be reachable from the build agent. This can be something like <code>https://qodana.internal.example</code>.</p>
</tab>
<tab title="Classic editor">
<procedure>
<step>Navigate to <ui-path>Pipelines | New pipeline | Use the classic editor</ui-path>, select the repository, and start from an <ui-path>Empty job</ui-path>.</step> 
<step>On the agent job, select the agent pool, and, if the %product% capability was added to the agent, under <ui-path>Demands</ui-path> add <code>qodana equals true</code>. 
Under <ui-path>Get sources</ui-path>, leave <code>shallow fetch off</code>.</step>
<step>
    <p>On the <ui-path>Variables</ui-path> tab, define the following variables:</p>
    <table style="header-column">
        <tr>
            <td><code>QODANA_TOKEN</code></td>
            <td>The project token, also enable <ui-path>Keep this value secret</ui-path></td>
        </tr>
        <tr>
            <td><code>QODANA_ENDPOINT</code></td>
            <td>The URL of the %premlite% instance</td>
        </tr>
        <tr>
            <td><code>QODANA_ROOT</code></td>
            <td>The %product% directory, i.e. <br/> <code>/opt/qodana</code> on Linux <br/> <code>C:\qodana</code> on Microsoft Windows</td>
        </tr>
        <tr>
            <td><code>QODANA_DIST</code></td>
            <td>The agent for the %dotnet% linter installation, i.e. <br/>
                <code>$(QODANA_ROOT)/dist/dotnet</code> on Linux <br/> <code>$(QODANA_ROOT)\dist\dotnet</code> on Microsoft Windows</td>
        </tr>
    </table>
</step>
<step><p>Add the following tasks in the following order:</p>

<p>Command line, only when analyses run on pull requests. In a pull request build, Azure checks out the merge commit, 
and without this step Qodana reports problems from the target branch as well. Script:</p>
<code-block lang="Shell">
    git checkout $(System.PullRequest.SourceCommitId)
</code-block>
<p>Under <ui-path>Control Options</ui-path>, set <ui-path>Run this task</ui-path> to <ui-path>Custom conditions</ui-path>, so that manual runs
skip it, with the condition:</p>
<code-block lang="Shell">
    eq(variables['Build.Reason'], 'PullRequest')
</code-block>
<p>
A script task, to check the installation and put the Qodana command line tool on the path of the job. Without the check, 
a missing or incomplete installation is reported much later, as an analysis failure:</p>
<tabs>
<tab title="Linux">
    <code-block lang="Bash">
        set -eu
        test -x "$(QODANA_ROOT)/cli/qodana"
        test -d "$(QODANA_DIST)"
        echo "##vso[task.prependpath]$(QODANA_ROOT)/cli"
    </code-block>
</tab>
<tab title="Windows">
    <code-block lang="PowerShell">
        if (-not (Test-Path "$(QODANA_ROOT)\cli\qodana.exe")) {
            throw "Qodana command line tool not found"
        }
        if (-not (Test-Path "$(QODANA_DIST)")) {
            throw "Qodana linter not found"
        }
        Write-Host "##vso[task.prependpath]$(QODANA_ROOT)\cli"
    </code-block>
</tab>
</tabs>
    <p>.NET only: the packages must be restored before the scan. Where these tasks are added to
        the pipeline that already builds the solution, nothing needs to be added. Otherwise, add a
        Command line task running:
    </p>
    <tabs>
        <tab title="Linux and Windows">
            <code-block lang="Bash">
                dotnet restore YourSolution.sln
            </code-block>
        </tab>
        <tab title="Windows, for a solution using packages.config">
            <code-block lang="PowerShell">
                msbuild -t:restore -p:RestorePackagesConfig=true YourSolution.sln
            </code-block>
        <p>Use this command if <code>msbuild</code> is on the path of the agent. Otherwise, add an <ui-path>MSBuild</ui-path> task
        instead of a <ui-path>Command line</ui-path> task, with the same arguments.</p>
        </tab>
    </tabs>
    <p>Qodana Scan: tick Use preinstalled Qodana CLI, keep PR Mode ticked, and set Qo-
dana CLI arguments to <code>--within-docker=false</code>. In a repository holding several projects,
add the same options as <code>EXTRA_ARGS</code>.</p>
<p>Expand <ui-path>Environment Variables</ui-path> and add the following name and value pairs. The values
refer to the variables defined on the <ui-path>Variables</ui-path> tab.</p>
<table>
    <tr>
        <td>Name</td>
        <td><code>QODANA_TOKEN</code></td>
        <td><code>QODANA_ENDPOINT</code></td>
        <td><code>QODANA_DIST</code></td>
    </tr>
    <tr>
        <td>Value</td>
        <td><code>$(QODANA_TOKEN)</code></td>
        <td><code>$(QODANA_ENDPOINT)</code></td>
        <td><code>$(QODANA_DIST)</code></td>
    </tr>
</table>
<p>When the configuration chosen in section 4.4 requires credentials for a package feed, add the corresponding pairs 
in the same <ui-path>Environment Variables</ui-path> section.</p>
<p>For an Azure Artifacts feed in the same collection, select <ui-path>Allow scripts to access the OAuth
token</ui-path> on the agent job and add:</p>
<table>
    <tr>
        <td>Name</td>
        <td><code>QODANA_NUGET_URL</code></td>
        <td><code>SYSTEM_ACCESSTOKEN</code></td>
    </tr>
    <tr>
        <td>Value</td>
        <td><code>$(QODANA_NUGET_URL)</code></td>
        <td><code>$(System.AccessToken)</code></td>
    </tr>
</table>
    <p>For a feed with credentials of its own, define the user and password as secret pipeline variables, then
    add:</p>
    <table>
        <tr>
            <td>Name</td>
            <td><code>QODANA_NUGET_URL</code></td>
            <td><code>QODANA_NUGET_USER</code></td>
            <td><code>QODANA_NUGET_PASSWORD</code></td>
        </tr>
        <tr>
            <td>Value</td>
            <td><code>$(QODANA_NUGET_URL)</code></td>
            <td><code>$(QODANA_NUGET_USER)</code></td>
            <td><code>$(QODANA_NUGET_PASSWORD)</code></td>
        </tr>
    </table>
</step>
</procedure>
</tab>
</tabs>

### Run analyses on pull requests

For Azure Repos, pull request triggers cannot be set in the pipeline file. They are configured as a
policy on the branch that pull requests target:

<procedure>
<step>Open <ui-path>Repos | Branches</ui-path>.</step>
<step>On the target branch, expand the menu and choose <ui-path>Branch policies</ui-path>.</step>
<step>Under <ui-path>Build validation</ui-path>, select <ui-path>+</ui-path>.</step>
<step>Choose the Qodana pipeline, and set <ui-path>Required</ui-path> or <ui-path>Optional</ui-path>.</step>
<step>If the repository holds several projects, set <ui-path>Path filter</ui-path> to the folder that pipeline
   analyses, for example <code>/backend/*</code>. A pull request touching only one project then triggers only
   its analysis.</step>
</procedure>

### Adapt the configuration to the project

Copy the `qodana.yaml` file from the directory matching the language of the project into the root of the 
repository: `azure-pipelines/dotnet`, azure-pipelines/jvm or azure-pipelines/js.

As supplied, the file analyses a project that needs nothing further. Anything beyond that is present
as a commented block stating when it applies. Uncomment what matches the project:

<table>
    <tr>
    <td>Case</td>
    <td>Action</td>
    </tr>
    <tr>
        <td>.NET: more than one .sln in the
        repository</td>
        <td>Uncomment dotnet.solution, with the same path
        as SOLUTION in azure-pipelines.yml, or as the
        restore task in the classic editor.</td>
    </tr>
    <tr>
        <td>.NET: packages come from an internal
        registry such as Nexus, which needs no
        credentials</td>
        <td>Nothing to uncomment. NuGet.Config in the
        repository refers to the feed and clears the default
        sources.</td>
    </tr>
    <tr>
        <td>.NET: the feed is an Azure Artifacts
        feed in the same collection</td>
        <td>Uncomment the bootstrap block for a feed in the
        same collection, and QODANA_NUGET_URL and
        SYSTEM_ACCESSTOKEN in the env of the scan step; in
        the classic editor, map both under Environment
        Variables as in section 4.3.2. The NuGet
        Authenticate task on its own is not enough,
        because the analysis itself can reach the feed again.</td>
    </tr>
<tr>
<td>.NET: packages come from an internal
registry such as Nexus, which has
credentials of its own</td>
<td>Uncomment the bootstrap block for any other feed,
and the three QODANA_NUGET_* lines in the env of
the scan step; in the classic editor, map them under
Environment Variables as in section 4.3.2. Add
the user and the password as secret pipeline
variables.</td>
</tr>
<tr>
<td>.NET: the solution uses source
generators</td>
<td>Add the dotnet build line to the bootstrap block.
The generated code does not exist until a build has
run.</td>
</tr>
</table>

qodana.yaml itself is the same file in both pipeline types. Map the values under env in YAML, or
under Environment Variables in Qodana Scan in the classic editor.
Where qodana.yaml gives a block in a Linux and a Windows form, uncomment the one matching
the operating system of the agent.
The pipeline can now be started from Pipelines > select the pipeline > Run pipeline.


#### Repositories containing several projects

Where one repository holds several projects, each is analysed separately, with its own Qodana
project, its own token and its own pipeline.