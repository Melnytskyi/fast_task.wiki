## Declaration
```c++
    class read_lock {
        task_rw_mutex& mutex;

    public:
        read_lock(task_rw_mutex& mutex)
            : mutex(mutex) {
            mutex.read_lock();
        }

        ~read_lock() {
            mutex.read_unlock();
        }
    };
```
This class implements the RAIL read lock/unlock for [task_rw_mutex](https://github.com/Melnytskyi/fast_task/wiki/task_rw_mutex).

## Usage
```c++
fast_task::task_rw_mutex mutex;
//...
{
    fast_task::read_lock lock(mutex);
    //...
}
```
