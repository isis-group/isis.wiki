# Simple file logging

### first create a log handler class
```c++
class FileLogger:public isis::util::MessageHandlerBase{
public:
    virtual void commit(const util::Message& mesg){
		static std::ofstream out("log");
		out << mesg.m_module << ":" << util::logLevelName( mesg.m_level ) << "#" << mesg.merge() << " [" << mesg.strTime() << "]" << std::endl;
	}
    FileLogger(LogLevel level):isis::util::MessageHandlerBase(level){}
    virtual ~FileLogger(){}
};
```

### then make the log modules use it
```c++
util::enableLog<FileLogger>(isis::notice);
data::enableLog<FileLogger>(isis::notice);
image_io::enableLog<FileLogger>(isis::notice);
```

Notice that each module will use its own instance of the handler. That's why the output stream is a static variable. That way it will be created only once. Another option would be to use util::Singletons::get<>().