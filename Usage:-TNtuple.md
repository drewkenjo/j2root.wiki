### How to save TNtuple from Java/Groovy to ROOT file:

```groovy
import org.jlab.jroot.ROOTFile
import org.jlab.jroot.TNtuple

def f1 = new ROOTFile('test.root')
def t1 = f1.makeNtuple('h22', 'title', 'x:y:z')

1000.times{                                                                                                                                                                                  
  t1.fill(it, it+Math.random(), it+Math.random())
}

t1.write()
f1.close()
```
