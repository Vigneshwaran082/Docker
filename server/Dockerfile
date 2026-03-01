FROM tomcat:10.1-jre17

# Step 2: Remove the default Tomcat webapps to keep it clean
RUN rm -rf /usr/local/tomcat/webapps/*

# Step 3: Copy your WAR file into the Tomcat webapps directory
# Renaming it to ROOT.war makes it accessible at http://localhost:8080/
COPY ./book-library-0.1.war /usr/local/tomcat/webapps/ROOT.war

# Step 4: Expose the standard Tomcat port
EXPOSE 8080

# Step 5: Start Tomcat
CMD ["catalina.sh", "run"]

