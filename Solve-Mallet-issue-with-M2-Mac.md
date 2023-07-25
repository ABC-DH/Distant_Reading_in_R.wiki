Welcome to the Distant_Reading_in_R wiki!



# Install the latest stable version of R from CRAN (tested on 4.3.1 (2023-06-16))
# Install a x86_64 build of Java (version 17 - it does not seem to work with versions 8 or 11) with 
brew tap homebrew/cask-versions && brew install --cask temurin17
# Add it to PATH with 
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
# finally run 
sudo -E R CMD javareconf
# Then open R and install.packages('rJava')

