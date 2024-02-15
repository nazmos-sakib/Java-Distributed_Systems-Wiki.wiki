## Server Side
* step 1. `Interface` of the sending object
* step 2. `Implement` of the Interface
* step 3. call `LocateRegistry` to build `RIM` 
```
        try {
            Registry r = java.rmi.registry.LocateRegistry.createRegistry(1099);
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
            InterfaceImpl obj = (Calculator) Naming.lookup("//localhost/Calculation");
            Integer.toString(obj.function(param...));
        } catch (RemoteException ex){
            if (ex.getMessage()!= null) {
                return ex.getCause().getMessage();
            } 
        } catch (NotBoundException | MalformedURLException ex) {
                Logger.getLogger(InterfaceImpl.class.getName()).log(Level.SEVERE, null, ex);
        }

```