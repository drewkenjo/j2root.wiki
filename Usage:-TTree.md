### How to save TNtuple from Java/Groovy to ROOT file:

```groovy
import org.jlab.jroot.ROOTFile

def f1 = new ROOTFile('test.root')
def t1 = f1.makeTree('h22', 'title', 'evid/I:runnum/I:x:y:z')

1000.times{
  t1.fill(it, 5000, it, it+Math.random(), it+Math.random())
}

t1.write()
f1.close()
```

The resulting ROOT file will contain `h22` tree


