# Basic Meetings Example
The basic example for the SE Tools MeetingsPlugin demonstrates a single 
meeting with a defined name, location, date, time, attendees, and a 
simple meeting agenda.

# Project Initialization
Like any Gradle project a SE Tools project can be created manually or using 
the Gradle InitPlugin tool.  Here we will demonstrate gradle init to 
illustrate the concept of Gradle Wrapper.

## Create a Skeleton Gradle Project
**Note:** Those familiar with Gradle can skip to [Applying SE Tools MeetingsPlugin](#applying-se-tools-meetingsplugin)
To initialize a skeleton project using the Gradle InitPlugin run the 
following in the project root directory:
<code>gradle init</code>

Gradle prompts the user to select a project type.  For the purposes of 
demonstrating SE Tools select a basic project, though any project type can 
use the SE Tools plugins.

Next Gradle prompts the user to select the build script Domain Specific 
Language (DSL).  For this example we select Groovy, though Koltin is 
acceptable with the proper modifications to the build script syntax.

The last parameter, for a basic Gradle project, is the project name.  We 
will use the default value, which is the project root directory name.

After Gradle completes the init task, the project directory should look like:    
├── build.gradle    
├── gradle    
│   └── wrapper    
│       ├── gradle-wrapper.jar    
│       └── gradle-wrapper.properties    
├── gradlew    
├── gradlew.bat    
└── settings.gradle    

### Project Scripts
Gradle projects can have many standard and custom build scripts.  The primary 
standard scripts are build.gradle, gradle.properties, and settings.gradle.  
The build.gradle script is the only required project script.  The 
settings.gradle is a special settings script that may only exist in the root 
directory of a multi-project configuration.  The gradle.properties file is a 
standard Java formatted properties file useful for setting properties used by 
the build scripts.  The properties in the project's gradle.properties file 
are merged with those in the ./gradle/gradle.properties file under the user's 
home directory.  While not explored in this example, the gradle.properties 
file in the user's home directory is useful for setting global properties 
necessary for Gradle to function properly, but that are not really part of 
the Gradle project and may vary from developer to developer.  This example 
only uses the build.gradles script.  See the 
[Gradle Documentation](https://docs.gradle.org/current/userguide/userguide.html) 
for complete information about build scripts.

The gradlew and gradlew.bat scripts and the gradle directory are not required 
for Gradle projects.  The Gradle InitPlugin creates these for using Gradle 
Wrapper.  Gradle Wrapper is a script for invoking a specific version of 
Gradle, which helps standardize builds and execution by users with different 
workstation configurations.  Gradle Wrapper is also useful for deployment 
since it is a compact (approx 56 kB) application that fetches, configures 
and executes the full Gradle installation.  **Note:** It is possible to spin 
custom Gradle Wrappers, which can be useful for standardizing settings and 
configuration across an enterprise.

## Applying SE Tools MeetingsPlugin
Now that we have a skeleton Gradle project to build on, the next step is to 
configure the settings for using SE Tools and apply the MeetingsPlugin.  
Modify the build.gradle file to include a buildscript block with the Maven 
Central and SE Tools repositories as shown below.    
**Source file:** [build.gradle](https://github.com/mfisch2011/setools/blob/0f015bf8508e1ff18c5af65df3691ca86a72f4c6/examples/basic-meetings-example/build.gradle)

    buildscript {
        repositories {
            mavenCentral()
            maven { url "https://raw.githubusercontent.com/mfisch2011/setools/nightly-releases/repository" }
        }
    }

The Maven Central repository is required to resolve most of the required 
dependencies.  The second Maven style repository is for the SE Tools 
nightly build repository that maintained inside the SE Tools GitHub 
repository.    
**Note:** The nightly build repository is only used in the example until 
we have our first release.  All links to the nightly build repository will 
be changed after the first release.

The next step is to add the MeetingsPlugin as a classpath dependency.  
This makes the plugin available at run time and allows us to apply the 
plugin to the project.    
**Source file:** [build.gradle](https://github.com/mfisch2011/setools/blob/6e356bfa830374783df7662467131afa25f526dc/examples/basic-meetings-example/build.gradle)

    buildscript {
        repositories {
            mavenCentral() //to resolve most dependencies
            maven { url "https://raw.githubusercontent.com/mfisch2011/setools/nightly-releases/repository" }
        }
    
        dependencies {
		    classpath "setools:meetings-plugin:0.0.0.72"
	    }
    }

We use the short convention for the dependency here.  The first part of the 
dependency "setools" is the group identifier. The second part 
"meetings-plugin" is the artifact identifier and corresponds to the jar 
file name.  The last part of the dependency is the version identifier.  See 
the [Gradle Documentation](https://docs.gradle.org/current/userguide/userguide.html) 
for complete information dependencies.

Adding a classpath dependency imports the dependency into the Gradle runtime 
classpath making it available during execution.  If repositories are 
properly configured, Gradle will also resolve and import all of the 
required dependencies.  If Gradle is unable to resolve or import 
dependencies execution is halted with an error message.

The last step is to apply the MeetingsPlugin to the project, which makes 
the APIs and tasks available to the project.  There are two methods to 
apply a plugin to a Gradle project.  Here we use the legacy apply method.    
**Source file:** [build.gradle](https://github.com/mfisch2011/setools/blob/643eb4b5e9a374813b283ad825d699bad6c878a3/examples/basic-meetings-example/build.gradle)

    buildscript {
        repositories {
            mavenCentral() //to resolve most dependencies
            maven { url "https://raw.githubusercontent.com/mfisch2011/setools/nightly-releases/repository" }
        }
    
        dependencies {
		    classpath "setools:meetings-plugin:0.0.0.72"
	    }
    }
    
    apply plugin: "setools.gradle.plugins.MeetingsPlugin"

**or**

    buildscript {
        repositories {
            mavenCentral() //to resolve most dependencies
            maven { url "https://raw.githubusercontent.com/mfisch2011/setools/nightly-releases/repository" }
        }
    
        dependencies {
		    classpath "setools:meetings-plugin:0.0.0.72"
	    }
    }
    
    plugins {
        id "setools.gradle.plugins.MeetingsPlugin"
    }
    
SE Tools plugins use the fully qualified name for the implementing class.  
Not all Gradle plugins use this naming convention.  Applying the 
MeetingsPlugin makes the MeetingsPluginExtension "meetingsPlugin" and the 
meeting lifecycle tasks (i.e. draftXxxAgenda, draftXxxxMinutes, 
draftXxxSlides, assembleXxxPresentation, publishXxxPresentation, and 
publishXxxMinutes) available to the project.  These tasks make use of the 
Meetings DSL in the "meetingsPlugin" to generate and publish draft agendas, 
minutes, slides, and presentations.

## Executing MeetingsPlugin
The MeetingsPlugin creates a separate build and publish lifecycle that for 
each defined meeting.  These lifecycles are also separated from the 
traditional Gradle build lifecycle.  This is done to allow the meeting 
artifact generation and publishing to live side-by-side with traditional 
Gradle builds without causing un-intended behavior.

After applying the MeetingsPlugin run the following to see the project tasks.

    gradle tasks --all
    
Output:    

    Build tasks
    -----------
    assemble - Assembles the outputs of this project.
    build - Assembles and tests this project.
    buildDependents - Assembles and tests this project and all projects that depend on it.
    buildNeeded - Assembles and tests this project and all projects it depends on.
    clean - Deletes the build directory.
    
    Build Setup tasks
    -----------------
    init - Initializes a new Gradle build.
    wrapper - Generates Gradle wrapper files.
    
    Help tasks
    ----------
    buildEnvironment - Displays all buildscript dependencies declared in root project 'basic-meetings-example'.
    components - Displays the components produced by root project 'basic-meetings-example'. [incubating]
    dependencies - Displays all dependencies declared in root project 'basic-meetings-example'.
    dependencyInsight - Displays the insight into a specific dependency in root project 'basic-meetings-example'.
    dependentComponents - Displays the dependent components of components in root project 'basic-meetings-example'. [incubating]
    help - Displays a help message.
    model - Displays the configuration model of root project 'basic-meetings-example'. [incubating]
    outgoingVariants - Displays the outgoing variants of root project 'basic-meetings-example'.
    projects - Displays the sub-projects of root project 'basic-meetings-example'.
    properties - Displays the properties of root project 'basic-meetings-example'.
    tasks - Displays the tasks runnable from root project 'basic-meetings-example'.
    
    Verification tasks
    ------------------
    check - Runs all checks.
    
    Other tasks
    -----------
    prepareKotlinBuildScriptModel
    
    Rules
    -----
    Pattern: clean<TaskName>: Cleans the output files of a task.
    Pattern: build<ConfigurationName>: Assembles the artifacts of a configuration.
    Pattern: upload<ConfigurationName>: Assembles and uploads the artifacts belonging to a configuration.

As shown in the output above, none of the meeting lifecycle tasks are available.  This is because the meeting lifecycle tasks are dynamically created for each meeting.  In order to make the meeting lifecycle tasks we first need to define a meeting.  To define project meetings we need to define an instance of the meetingsPlugin extension and one or more meetings.  For the basic meeting example we define a single meeting below.

**Source file:** [build.gradle](https://github.com/mfisch2011/setools/blob/643eb4b5e9a374813b283ad825d699bad6c878a3/examples/basic-meetings-example/build.gradle)

    meetingsPlugin {
        meetings {
            //our first meeting
            meeting {
                name = "Test Meeting"
                location = "Super Secret Conference Room"
                time = "14:00"
                date = "1/1/2020"
                attendees = ["Billy Joe Bob","Suzy Q."]
            }
        }
    }

Now we re-run  
    gradle task --all

Output:

    ....
    Test Meeting tasks
    ------------------
    assembleTestMeetingPresentation - Assemble the presentation for the Test Meeting
    draftTestMeetingAgenda - Draft the agenda for the Test Meeting
    draftTestMeetingAgendaSlide - Draft the agenda slide for the Test Meeting
    draftTestMeetingBackupsSlide - Draft the backups slide for the Test Meeting
    draftTestMeetingMinutes - Draft the minutes for the Test Meeting
    draftTestMeetingSlides - Draft the slides for the Test Meeting
    draftTestMeetingTitleSlide - Draft the title slide for the Test Meeting
    publishTestMeetingMinutes - Publish the minutes for the Test Meeting
    publishTestMeetingPresentation - Publish the presentation for the Test Meeting
    testMeeting - The milestone or culminating task for the Test Meeting
    ....

We see that the project now has a set meeting lifecycle tasks for Test Meeting.

To generate and publish meeting artifacts you can either run each task 
individually, or run the target task (i.e. assembleXxxPresentation or 
publishXxxPresentation) which will run all dependent tasks.  The difference 
between assembleXxxPresentation and publishXxxPresentation is that 
publishXxxPresentation copies the assembled presentation to the configured 
publishing location.  Here we run assembleXxxPresentation.

    gradle assembleTestMeetingPresentation

After execution the project structure is:    
<pre>
├── build.gradle    
├── gradle    
│   └── wrapper    
│       └── gradle-wrapper.properties    
├── gradlew    
├── gradlew.bat    
├── settings.gradle    
└── src    
    └── meetings    
        └── Test Meeting    
            ├── testMeetingAgenda.docx    
            ├── testMeetingAgendaSlide.pptx    
            ├── testMeetingBackupsSlide.pptx    
            ├── testMeetingPresentation.pptx    
            └── testMeetingTitleSlide.pptx    
</pre>
            
As shown above, assembleTestMeetingPresentation creates a series of .pptx 
slides (i.e. testMeetingXxxSlide.pptx) for each section of the meeting.  
It then assembles the slides into a single presentation (i.e. 
testMeetingPresentation.pptx).  It also generates a draft meeting agenda 
(i.e. testMeetingAgenda.docx).  The meeting source documents are maintained 
in a special "meetings" sourceSet to keep them segregated from the rest of 
the project source files.  This prevents unintended behaviors which could 
occur if they were maintained in a more traditional Gradle location such as 
resources.

**Generated Slides:**    
<kbd><img src="assets/images/testMeetingTitleSlide1.png" alt="Test Meeting Title Slide" width="400"></kbd>    
<kbd><img src="assets/images/testMeetingAgendaSlide1.png" alt="Test Meeting Agenda Slide" width="400"></kbd>    
<kbd><img src="assets/images/testMeetingBackupsSlide1.png" alt="Test Meeting Backups Slide" width="400"></kbd>    

Each meeting generates a title slide, agenda, and backups slide by default.        

## Adding Meeting Topics
Slides for meeting topics are inserted between the meeting agenda and the 
backups slide.  To demonstrate this we add two agenda items and two sub 
topics to Test Meeting.

**Source file:** [build.gradle](https://github.com/mfisch2011/setools/blob/e6e21a34b3abd4e7ee96d1ee3cbec8bdc641818a/examples/basic-meetings-example/build.gradle)

    meetingsPlugin {
        meetings {
            //our first meeting
            meeting {
                name = "Test Meeting"
                location = "Super Secret Conference Room"
                time = "14:00"
                date = "1/1/2020"
                attendees = ["Billy Joe Bob","Suzy Q."]
                
                agenda {
                    topic { text = "Test Topic 1" }
                    topic {
                        text = "Test Topic 2"
                        formatter = "setools.gradle.tasks.DraftContentSlide"
                        
                        subItems {
                            topic { text = "Sub-Topic A" }
                            topic { text = "Sub-Topic B" }
                        }
                    }
                }
            }
        }
    }

The first topic demonstrates the only required field for a topic, the topic 
text/title.  The second topic demonstrates the formatter field, which is 
used to control the type of slide generated, and sub-items.

Re-generate the presentation:

    gradle assembleTestPresentation
    
After execution the project structure is:    
<pre>
├── build.gradle    
├── gradle    
│   └── wrapper    
│       └── gradle-wrapper.properties    
├── gradlew    
├── gradlew.bat    
├── settings.gradle    
└── src    
    └── meetings    
        └── Test Meeting    
            ├── testMeetingAgenda.docx    
            ├── testMeetingAgendaSlide.pptx    
            ├── testMeetingBackupsSlide.pptx    
            ├── testMeetingPresentation.pptx    
            ├── testMeetingSubTopicASlide.pptx    
            ├── testMeetingSubTopicBSlide.pptx    
            ├── testMeetingTitleSlide.pptx    
            ├── testMeetingTopic1Slide.pptx    
            └── testMeetingTopic2Slide.pptx    
</pre>

The testMeetingTopic1Slide.pptx, testMeetingTopic2Slide.pptx, 
testMeetingSubTopicASlide.pptx, and testMeetingSubTopicBSlide.pptx were 
generated for the new agenda items.

**Note:** The testMeetingSubTopicASlide.pptx and 
testMeetingSubTopicBSlide.pptx are erroneously generated.  An error in 
the meeting lifecycle registration currently registers tasks for topics 
with formatter = "setools.gradle.tasks.DraftContentSlide" which are not used 
(this formatter includes sub-topics as bullets on parent slide).  
Additionally, these slides are not included by default into the generated 
presentation which is the intended outcome for this formatter (i.e. a single 
slide with bullets).  A future bug fix will remove these extra tasks and 
their outputs.

If you examine the modification times for all of the .pptx files you will 
see that testMeetingAgendaSlide.pptx, testMeetingBackupsSlide.pptx, and 
testMeetingAgendaSlide.pptx were not modified.  Gradle has an incremental 
build mechanism that prevents execution of tasks when there are no changes 
to the inputs.

**Note:** Currently a bug with the task generation process short circuits 
the incremental build mechanisms.  A bug fix implementing as specialized 
getInputs() method will map topic and meeting properties to individual 
task input and output properties.

**Note:** Currently there is a bug in the OOXMLUtils.merge utility.  
Formatting on the individual slides is correct, but when slides are appended 
to the presentation using the OOXMLUtils.merge method formatting is not 
maintained.  The fix will probably require low-level xml merging and 
namespace resolution.  Since there is also an issue with opening the 
generated .pptx files in Windows for some unknown reason, this will be put 
on the back-burner in favor of developing a different, probably LaTex based 
document generation tool.

## Conclusion
This is a lot of work for what amounts to a template .pptx file.  However, 
it establishes an extensible framework that allows us to perform more 
advanced tasks and document generation.  In the next example we show how to 
build on this framework to create more advanced meetings.