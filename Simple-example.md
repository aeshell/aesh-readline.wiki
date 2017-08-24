# A very simple example of how to use Æsh-Readline

    import org.aesh.readline.Readline;
    import org.aesh.readline.ReadlineBuilder;
    import org.aesh.readline.tty.terminal.TerminalConnection;
    import org.aesh.terminal.Connection;

    import java.io.IOException;
    import java.util.function.Consumer;

    /**
     * A very simple example where we use the default values and create a simple
     * terminal application that reads the input and returns it.
     * Typing "exit" or ctrl-c/ctrl-d will exit the program.
     *
     * @author <a href="mailto:stale.pedersen@jboss.org">Ståle W. Pedersen</a>
     */
    public class SimpleExample implements Consumer<Connection> {

        public static void main(String... args) throws IOException {
            //we're setting up readline to read when connection receives any input
            //note that this needs to be done after every time Readline.readline returns
            new TerminalConnection(new SimpleExample());
        }

        @Override
        public void accept(Connection connection) {
            read(connection, ReadlineBuilder.builder().enableHistory(false).build(), "[aesh@rules]$ ");
            //lets open the connection to the terminal using this thread
            connection.openBlocking();
        }

        private void read(Connection connection, Readline readline, String prompt) {
            readline.readline(connection, prompt, input -> {
                //we specify a simple lambda consumer to read the input thats returned
                if(input != null && input.equals("exit")) {
                    connection.write("we're exiting\n");
                    connection.close();
                }
                else {
                    connection.write("=====> "+input+"\n");
                    //lets read until we get exit
                    read(connection, readline, prompt);
                }
            });
        }
    }