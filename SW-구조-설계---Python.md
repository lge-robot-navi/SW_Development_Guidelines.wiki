<pre>
<code>
import abc

class 추상클래스명(metaclass=abc.ABCMeta):

    @abc.abstractmethod
    def 추상메소드(self):
        pass
</code>
</pre>


<pre>
<code>
import abc          # Abstract Base Class


class AbstractClass(metaclass=abc.ABCMeta):
    def __init__(self):
        pass

    @abc.abstractmethod
    def operation(self):
        pass


class ConcreteClass(AbstractClass):
    def __init__(self):
        pass

    def operation(self):
        print("operation")

# ---------------------------------------------

c = ConcreteClass()
c.operation()

</code>
</pre>