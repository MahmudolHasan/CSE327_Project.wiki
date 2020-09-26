 ### PHP Unit Testing with **"PHPUnit"**
##   Description
We are writing  our code on PHP so we need to know how to write unit tests.
Ideally have PHP and Composer installed, but a brief overview of installing these will be covered.
PHPUnit supports the declaration of explicit dependencies between test methods. 
Such dependencies do not define the order in which the test methods are to be executed but they allow the returning of an instance of the test fixture by a producer and passing it to the dependent consumers.

* 1. A producer is a test method that yields its unit under test as return value.
* 2. A consumer is a test method that depends on one or more producers and their return values.
 ## Example
?`php
use PHPUnit\Framework\TestCase;

class StackTest extends TestCase
{
    public function testPushAndPop()
    {
        $stack = [];
        $this->assertSame(0, count($stack));

        array_push($stack, 'foo');
        $this->assertSame('foo', $stack[count($stack)-1]);
        $this->assertSame(1, count($stack));

        $this->assertSame('foo', array_pop($stack));
        $this->assertSame(0, count($stack));
    }
}`
### Link for Tutorial and install :-https://www.udemy.com/course/php-unit-testing/?utm_source=adwords&utm_medium=udemyads&utm_campaign=WebDevelopment_v.PROF_la.EN_cc.ROW_ti.8322&utm_content=deal4584&utm_term=_._ag_80385735355_._ad_437497334064_._kw__._de_c_._dm__._pl__._ti_dsa-774930032289_._li_9069474_._pd__._&matchtype=b&gclid=Cj0KCQjwzbv7BRDIARIsAM-A6-2blIv739PlBp-tUHJZkjinAv2Y-GAANeKwUzoOjbkGLI08jt8Ka48aApwLEALw_wcB


