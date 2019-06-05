**Components and Props**

"Conceptually, components are like JavaScript functions."

Given the following function;

function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

The fact that it accepts at least one prop(erties), makes it a component. 

Or in the following code snippet;

class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}

We can an ES6 _class_ to define a component