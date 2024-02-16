## Server Side
* step 1. `Interface` of the sending object
```
public interface Calculator extends Remote{
    int plus(int firstNumber, int secondNumber) throws RemoteException;
.
.
}
```
* step 2. `Implement` of the `Remote` Interface
```
public class LibraryImpl extends UnicastRemoteObject implements Library { 
    public LibraryImpl () throws RemoteException {...}
... 
}

```
* step 3. call `LocateRegistry` to build `RMI` 
```
        try {
            Registry r = java.rmi.registry.LocateRegistry.createRegistry(1099); //default port is 1099
            r.rebind("path", new InterfaceImpl());
            System.out.println("Server is connected and ready for operation.");
        } catch (RemoteException e) {
            System.out.println("Server not connected: " + e);
            e.printStackTrace();            
        }
```

## Client Side
```
        try {
            Interface obj = (cast to Interface) Naming.lookup("//localhost/Calculation"); //. //host:port/name 
            Integer.toString(obj.function(param...));
        } catch (RemoteException ex){
            if (ex.getMessage()!= null) {
                return ex.getCause().getMessage();
            } 
        } catch (NotBoundException | MalformedURLException ex) {
                Logger.getLogger(InterfaceImpl.class.getName()).log(Level.SEVERE, null, ex);
        }

```