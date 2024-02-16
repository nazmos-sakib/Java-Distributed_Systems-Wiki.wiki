1. Single threaded server
 >*  ServerSingleThreaded
 >*  ClientEachConnectionNew 
2. multi threaded server
 >*  ServerMultiThreaded 
 >*  ClientAlwaysConnected


## Server Single Communication
***

## Server Side
```
        String collectMessages = "";
        try {
            ServerSocket server = new ServerSocket(5555);

            while (true){
                Socket socket = server.accept();
                BufferedReader reader = new BufferedReader(new InputStreamReader(socket.getInputStream()));
                PrintWriter writer = new PrintWriter(socket.getOutputStream());
                String input = reader.readLine();
                collectMessages += input + " ";
                writer.println(collectMessages);
                writer.flush();
                socket.close();
            }
        } catch (Exception e){
            e.printStackTrace();
        }
```

## Client Side
* `Implement of the Clint Class`
```
public class Client {
    public static String sendAndReceive(String message){
        //TODO add implementation

        Socket socket = null;
        BufferedReader reader = null;
        PrintWriter writer = null;
        String result = "";

        try {
            socket = new Socket("localhost",5555);
            reader = new BufferedReader(new InputStreamReader(socket.getInputStream()));
            writer = new PrintWriter(socket.getOutputStream());
            writer.println(message);
            writer.flush();
            result = reader.readLine();
        } catch (Exception e){
            e.printStackTrace();
        } finally {
            try {
                socket.close();
            } catch (Exception e){
                e.printStackTrace();
            }
        }
        return result;
    }
}

```
* `call the class`
```
String message = Client.sendAndReceive("message");
messages.setText(message);
```

## Server Multicommunication
***
## Server Side
## Clint side