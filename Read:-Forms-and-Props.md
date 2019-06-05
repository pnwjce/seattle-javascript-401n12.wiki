**Components and Props**

**"Conceptually, components are like JavaScript functions."**

Given the following function, the fact that it accepts at least one prop(erties), makes it a component.;


function Welcome(props) {
  return h1 Hello, {props.name} /h1;
}



Or in the following code snippet, we can an ES6 _class_ to define a component;

class Welcome extends React.Component {
  render() {
    return h1 Hello, {this.props.name} /h1 ;
  }
}

We can an ES6 _class_ to define a component