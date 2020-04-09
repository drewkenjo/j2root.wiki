### How to save histograms and graphs from Java/Groovy to ROOT file:
```groovy
import org.jlab.jroot.ROOTFile
import org.jlab.groot.data.H1F
import org.jlab.groot.data.H2F
import org.jlab.groot.data.GraphErrors

def h1 = new H1F("h1","title h1",100,-3,3)
def h2 = new H2F("h2","title h2",100,-3,3,100,0,10)
def gr = new GraphErrors("gr")

def ff = new ROOTFile('test0.root')
ff.writeDataSet(h1)
ff.writeDataSet(h2)
ff.writeDataSet(gr)
ff.close()
```
