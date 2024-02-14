# Thread

### Class Implementation
***

it is best to ***`extends`*** Thread class in another class when `run()`

```
public class ThreadExtended extends Thread{
    int param;
    int result;
    public ThreadExtended(int param){ this.param=param;}
    @Override
    public void run(){
        // TODO work with param
        
    }
    public String getResult() {
        return result;
    }
}

```
### Useage
***

1. create some Array object of the ThreadExtended
2. start the Thread
3. wait until all thread are finished
4. collect data from each thread

```
        ThreadExtended[] threads = new ThreadExtended[4];
        for(int i = 0; i < threads.length; i++){
            threads[i] = new ThreadExtended(param);
        }

        for(int i = 0; i < threads.length; i++){
            threads[i].start();
        }
        for (int i = 0; i < threads.length; i++){
            try {
                threads[i].join();
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
        }
        int result = threads[0].getResult();
        for(int i = 1; i < threads.length; i++){
            if (threads[i].getResult().length() > result.length()){
                result = threads[i].getResult();
            }
        }
```
### Run something for ever
***
```
    @Override
    public void run(){
        // TODO work with param
        while (!Thread.currentThread().isInterrupted()){
            // Do Something
        }
    }
```
### End a thread
***
`thread.interrupt();`
