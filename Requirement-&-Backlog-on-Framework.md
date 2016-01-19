# Description

Below content is formatted in 

    RequirementID----Requirement short description

    * Sub detail backlog

structure. FW is the abbr. for framework. -T means this is a temporary requirement.

# Requirements
### FW-1		Framework design	
    *  How many modules should this software have?
    *  Based on backlog 1, how to separate them to different layers?
### FW-2-T	Software argument parser	
    * Implement class which can check incoming arguments and correctly store/react.
### FW-3-T		File I/O	
    Implement class which can:
    * Open file
    * Read file
    * Write file(just log file)
    * Close file
    * Change file mode
    * Buffer file content to memory"
### FW-4-T	Module level communication layer(Something like IPC)	
    * Define module communication protocols/messages/signals
### FW-5-T	GCS checker	
    * Implement class which can check python code in google coding style rules.
### FW-6-T	Log generator	
    Implement class which can:
    * Generate log to log file
    * Generate log to console
    * Generate log with different levels
    * Generate log depends on module selections
### FW-7-T Web printer	
    * Implement class which can show GCS checking results on webpage