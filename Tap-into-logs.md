Logger logger = (Logger) LoggerFactory.getLogger(TargetClass.class);
ListAppender<ILoggingEvent> listAppender = new ListAppender<>();
listAppender.start();
logger.addAppender(listAppender);

// call method to execute test

List<ILoggingEvent> logList = listAppender.list;
logList.get(1).getFormattedMessage();
