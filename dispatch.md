Generic wrappers for the double dispatch.

Under the hood it does 2 dynamic casts, but the purpose of this library is not all-beating performance, but convenient semantics. After all dynamic cast not necessarily is the main performance bottleneck.

== examples ==

=== non-invasive ===

Suppose, we do not want the classes '''human''' and '''wolf''' to be coupled with '''dispatch::dispatched''' (e.g. they are legacy classes that we cannot change) defined as following:

 struct animal
 {
     virtual const char* name() const = 0;
     virtual ~animal() {}
 };
 
 struct human : public animal { const char* name() const { return "human"; } };
 
 struct wolf : public animal { const char* name() const { return "wolf"; } };
 
 struct star {};

'''human''' and '''wolf''' made inheriting from '''animal''' just for an example. It does not matter whether those classes are related. E.g. '''star''' does not relate to '''human''' or '''wolf''' anyhow.

Now, define a convenience wrapper (we don't have to, but it will make the rest of the code more succinct):

 #include <comma/dispath/dispatched.h>
 
 template < typename T > struct dispatched : public comma::dispatch::dispatched< dispatched< T > >
                                           , public T
 {};

Define handlers:

 struct macho : public dispatch::handler_of< dispatched< human > >
              , public dispatch::handler_of< dispatched< wolf > >
              , public dispatch::handler_of< dispatched< star > >
 {
     void say_hi_to( const animal& a ) const { std::cerr << "    said hi to a " << a.name() << std::endl; }
     void shoot( const animal& a ) const { std::cerr << "    shot a " << a.name() << std::endl; }
 };
 
 struct hunter : public macho
 {
     void handle( dispatched< human >& h ) { say_hi_to( h ); }
     void handle( dispatched< wolf >& w ) { shoot( w ); }
     void handle( dispatched< star >& s ) { std::cerr << "    saw a star" << std::endl; }
 };
 
 struct soldier : public macho
 {
     void handle( dispatched< human >& h ) { shoot( h ); }
     void handle( dispatched< wolf >& w ) { say_hi_to( w ); }
     void handle( dispatched< star >& s ) { std::cerr << "    saw aliens landing" << std::endl; }
 };

Define main:

 int main( int, char** )
 {
     macho* h = new hunter;
     macho* s = new soldier;
     dispatch::dispatched_base* dh = new dispatched< human >;
     dispatch::dispatched_base* dw = new dispatched< wolf >;
     dispatch::dispatched_base* ds = new dispatched< star >;
     std::cerr  << std::endl << "hunter:" << std::endl;
     dh->dispatch_to( h );
     dw->dispatch_to( h );
     ds->dispatch_to( h );
     std::cerr  << std::endl << "soldier:" << std::endl;
     dh->dispatch_to( s );
     dw->dispatch_to( s );
     ds->dispatch_to( s );
     return 0;
}

The output should be:

 hunter:
     said hi to a human
     shot a wolf
     saw a star

 soldier:
     shot a human
     said hi to a wolf
     saw aliens landing
