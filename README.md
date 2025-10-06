/**
 * dependency_graph.ts
 *
 * Builds and analyzes dependency graphs from project manifests.
 */
type Node = { name:string; deps:string[] };

class DepGraph {
  nodes:Record<string,Node>={};
  add(name:string,deps:string[]){ this.nodes[name]={name,deps}; }
  getAllDeps(name:string,seen=new Set<string>()):string[]{
    if(seen.has(name)) return [];
    seen.add(name);
    const node=this.nodes[name];
    if(!node) return [];
    return [...node.deps, ...node.deps.flatMap(d=>this.getAllDeps(d,seen))];
  }
  detectCycles():string[][]{
    const cycles:string[][]=[];
    const path:string[]=[];
    const visit=(name:string)=>{
      if(path.includes(name)){
        cycles.push([...path.slice(path.indexOf(name)),name]);
        return;
      }
      path.push(name);
      for(const d of this.nodes[name]?.deps??[]) visit(d);
      path.pop();
    };
    for(const n in this.nodes) visit(n);
    return cycles;
  }
}

// demo
const g=new DepGraph();
g.add('A',['B']);
g.add('B',['C']);
g.add('C',['A']); // cycle
console.log('All deps of A:',g.getAllDeps('A'));
console.log('Cycles:',g.detectCycles());
