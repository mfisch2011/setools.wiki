#Systems Engineering Toolset Project

##Project Description
The Systems Engineering Toolset (SETools) Project aims to develop an opensource set of tools for performing Model Based Systems Engineering (MBSE).

##Contributors

///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
TODO: Put everything below this line into a page for developers...

##Technical Processes
The development processes of this project are being used as an incubator for testing a hybrid approach to systems engineering combining elements of traditional systems engineering with elements of Model Driven Architecture and Agile development.  This is a work in process, so the these processes are likely to evolve over time.

###Systems Engineering
TODO:add figure of process

###Configuration Management
TODO:add figure of process

###Document Management and Peer Review
TODO:add figure of process

####Project Structure
The project uses a standard multi-project Gradle structure.  Each sub-project has a separate directory.  Main source files are located in src/main/java and source code for testing is located in src/test/java.  Non-source files (i.e. resources) that should be packaged with the complied code are located in src/main/resources and src/test/resources respectively.

In addition to the standard Gradle project layout SETools uses a docs folder under each sub-project.  The docs folder has two sub-directories: notes and reports.  The notes folder is used to collect working documents and notes that will be used to develop final documents.  Each whitepaper/technical report is compiled using LaTeX and is located in a separate folder under reports.

###Coding Standard
Currently no specific coding standard has been established, but the use of standard coding conventions will aid code review and speed the incorporation process.  This is likely to change, but strict coding style is being deferred for the sake of being more inclusive.  Coding style will be re-evaluated as the developer population expands and coding tools become available.