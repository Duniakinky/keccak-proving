# No extremal silent (6,9) place: the reducible nonics close pr-52's degree-9 row

## Summary

pr-52 catalogued every silent, `delta = 0` linked-CRT place of modulus
degree at most 8 and showed the extended optimum over that catalog is
exactly `2k - 12` for `30 <= k <= 64`. Its degree 9-14 table left one
row open at degree 9: a single extra coprime silent place `(6, 9)`
would reach width 51 at `k = 32`, and a `(5, 9)` place would reach
width 115 at `k = 64`. pr-52 excluded a silent 5-set on every
irreducible nonic, and stated explicitly that reducible nonics were
not searched.

This note searches them. There are 128 monic nonics coprime to
`x(x+1)` — the only nonics that can pair with either pr-34 center,
since both centers contain `x(x+1)`. Of these, 56 are irreducible
(pr-52: no silent 5-set) and 72 are reducible. For every one of the
72 reducible linkable nonics, an exact branch-and-bound over pr-52's
decoder criterion proves there is **no silent 6-set**. Hence:

1. **No extremal `(6, 9)` silent place exists** on any modulus that
   can pair with a pr-34 center. The degree-9 row of pr-52's table is
   closed for `k = 32`: no single degree-9 place reaches width 51.
2. Silent `(5, 9)` places do exist on reducible nonics (explicit
   witnesses below), but every such modulus is a product of
   prime-power factors already in the degree `<= 8` catalog, with
   factor arities summing to 5 at the same total degree 9. In the
   group-knapsack selection they are therefore exactly
   split-equivalent: using the composite place blocks precisely the
   prime powers whose separate places give the same arity at the same
   width. The extended optimum stays exactly `2k - 12`.
3. The exact values are `a_max = 5` for 52 of the 72 reducible
   linkable nonics and `a_max <= 4` for the other 20, matching the
   prime-power split sum in every case: there is no superadditivity
   at degree 9 among linkable moduli. Irreducibles have
   `a_max <= 4` (pr-52).

Scope: pr-34's linked-CRT framework with its two centers, silent
`delta = 0` non-center places. This does not prove
`¬PolyRMFE 32 51`, construct width 51, or search new center blocks
or degrees 10-14.

## 1. Model

As in pr-52: a non-center place has monic modulus `g` of degree `n`,
encoder columns `w_1..w_a` of degree `<= n-2` (silent), and decoder
rows `p_j` with `p_j(w_s w_t mod g) = 1` iff `s = t = j`
(`delta = 0`). By pr-52's decoder criterion, such a place exists iff
some `w_1..w_a` of degree `<= n-2` satisfy, for every `j`,

`w_j^2 mod g ∉ span{ w_s w_t mod g : s <= t, (s,t) != (j,j) }`.

Subsets of valid sets are valid (downward closure), so excluding a
6-set excludes every larger arity. A silent `(a, n)` place is a
`PolyRMFE a (n-1)` (pr-52 transfer lemma), so a `(6, 9)` place is
exactly an extremal `PolyRMFE 6 8` inside this framework.

Linkability: pr-34's centers factor as
`6342 = x(x+1)(x^2+x+1)(x^4+x+1)(x^4+x^3+1)` and
`28086 = x(x+1)(x^4+x+1)(x^4+x^3+1)(x^4+x^3+x^2+x+1)`.
A non-center modulus must be coprime to the center it pairs with;
both centers contain `x(x+1)`, so every usable nonic is coprime to
`x(x+1)`. There are 128 such monic nonics: 56 irreducible, 72
reducible. Searching all 72 reducible ones therefore covers every
modulus usable with either center.

## 2. Result 1: no silent 6-set on any reducible linkable nonic

The substitution `x -> x+1` pairs the 72 moduli into 36 pairs with
equal `a_max` (it preserves column degree, hence silence, and the
decoder criterion). For one representative of each pair, exact
branch-and-bound over the decoder criterion (Appendix) with target
arity 6 exhausts the search space and finds no valid 6-set
(231,415,056 search nodes in total). A second pass with target
arity 5 determines the exact values: 26 representatives attain 5
and 10 do not, i.e. 52 of the 72 moduli have `a_max = 5` and 20
have `a_max <= 4`. The search maintains, for the current set
`S`, the span of all pair products and, for each `j`, the span of
pair products other than `w_j^2`; a candidate extends `S` iff its
square avoids the first span plus cross terms and every diagonal
avoids its span plus the new products — exactly the decoder
criterion for `S ∪ {u}`. A branch is pruned when the pair products
already span the whole 9-dimensional ring, since then no further
square can avoid the span. Candidates are enumerated in increasing
order, so every 6-subset is either visited or pruned by a condition
that no valid superset can satisfy.

Combined with pr-52's irreducible-nonic threshold search (no silent
5-set, hence no 6-set), **no linkable nonic admits a silent 6-set**.

## 3. Result 2: (5,9) places exist but are split-equivalent

Silent 5-sets do exist on reducible nonics. Two explicit examples,
with decoder rows verified by brute force over all `2^9` functionals:

- `g = 551 = 13 · 115` (codes), columns `[175, 155, 81, 230, 115]`,
  decoder rows `[298, 322, 264, 92, 185]`. Coprime to both centers.
- `g = 577 = 11 · 87`, columns `[49, 98, 58, 249, 174]`, decoder
  rows `[469, 415, 234, 157, 116]`. Coprime to both centers.

These do not improve the packing. In pr-52's group knapsack, each
irreducible `q` not dividing the center is used at most once, as a
prime power `q^e`, with value `a_max(q^e)` and cost `deg q^e`. A
reducible nonic place `g = ∏ q_i^{e_i}` of arity 5 and degree 9
occupies exactly its prime-power factors. For every linkable
reducible nonic, the factor arities from pr-52's degree `<= 8`
catalog sum to exactly the `a_max` computed here (5 or 4; the two
prime-power nonics `743 = (x^2+x+1)^3` and its pair `925` have
`a_max <= 4` at cost 9, worse than their own split options):
for example `551 = 13 · 115` splits as a `(2,3)` cubic place plus a
`(3,6)` sextic place, arity `2 + 3 = 5` at width `3 + 6 = 9` —
identical to the composite. The same holds across the factor types
`(2,7)`, `(3,6)`, `(4,5)`, `(2,3,4)`, `(2,2,5)`, `(3,3,3)`,
`(2,2,2,3)`: no linkable nonic is superadditive, i.e. none beats the
sum of its prime-power split. Adding all 72 nonic places to the
catalog therefore leaves the group-knapsack optimum at exactly
`2k - 12` for every `30 <= k <= 64`, and in particular width 115 at
`k = 64` is not reached by any degree-9 place.

## 4. Reproduction

- `amax5.c` (Appendix) is the exact threshold search. The 36
  representatives (one per `x -> x+1` pair) are
  `517 521 527 541 551 555 565 569 575 577 583 589 595 597 611 625
  635 641 651 653 659 671 681 689 699 707 709 713 727 733 737 743
  747 749 755 767`; `./amax5 9 6 reps` prints `none` for every one,
  and `./amax5 9 5 reps` prints a witness 5-set for exactly the 26
  representatives listed as attaining 5 in Section 2's census
  (all except `555 569 583 625 653 699 709 727 743 755`).
- Cross-checks sharing no code with the search: the two `(5,9)`
  witnesses above were re-verified by enumerating all decoder
  functionals directly; the factor-type census of the 72 moduli is
  `(4,5):18, (3,6):18, (2,7):18, (2,3,4):6, (2,2,5):6, (3,3,3):4,
  (2,2,2,3):2` by irreducible-factor degrees; and the search was
  validated against pr-52's degree-8 values (it finds 5-sets exactly
  where the catalog has `a_max = 5` and none where `a_max = 4`).

## 5. Limits

- Exhaustive computation plus the decoder criterion; not a Lean
  proof.
- Scoped to pr-34's framework and centers. Degrees 10-14 and new
  center blocks remain open; at degree 10 an extremal place would
  need arity 7 (`k = 32`) or a superadditive `(6,10)` (`k = 64`).
- It does not address the AND-gate, sponge or GKR goals.

## Appendix: `amax5.c`

```c
// Threshold search with incremental span bases. Usage: amax5 N TARGET listfile
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
typedef unsigned int u32;
static int n,NV,TARGET; static u32 g; static unsigned short *prod;
static u32 mulmod(u32 a,u32 b){u32 r=0;for(int i=0;i<32;i++) if(b>>i&1) r^=a<<i;
  for(int i=31;i>=n;i--) if(r>>i&1) r^=g<<(i-n); return r;}
static inline int ins(u32 *B,u32 v){for(int i=n-1;i>=0;i--) if(v>>i&1){ if(!B[i]){B[i]=v;return 1;} v^=B[i];} return 0;}
static inline int inspan(const u32 *B,u32 v){for(int i=n-1;i>=0;i--) if(v>>i&1){ if(!B[i]) return 0; v^=B[i];} return 1;}
// state: S[0..a), Ball=span(all products), Bj=span(products except diag j)
typedef struct { u32 all[16]; u32 bj[8][16]; int rank; } State;
static int S[16]; static long nodes;
// can u extend S (size a, state st)? if yes and child!=NULL fill child state
static int extendable(int a,const State *st,int u,State *child){
  u32 cross[8]; for(int i=0;i<a;i++) cross[i]=prod[S[i]*NV+u];
  u32 uu=prod[u*NV+u];
  // u diag: uu not in Ball + span(cross)
  { u32 B[16]; memcpy(B,st->all,sizeof B);
    for(int i=0;i<a;i++) ins(B,cross[i]);
    if(inspan(B,uu)) return 0; }
  // each j diag
  for(int j=0;j<a;j++){ u32 B[16]; memcpy(B,st->bj[j],sizeof B);
    for(int i=0;i<a;i++) ins(B,cross[i]);
    ins(B,uu);
    if(inspan(B,prod[S[j]*NV+S[j]])) return 0; }
  if(child){
    memcpy(child->all,st->all,sizeof child->all);
    for(int i=0;i<a;i++) ins(child->all,cross[i]);
    ins(child->all,uu);
    child->rank=0; for(int i=0;i<n;i++) if(child->all[i]) child->rank++;
    for(int j=0;j<a;j++){ memcpy(child->bj[j],st->bj[j],sizeof child->bj[j]);
      for(int i=0;i<a;i++) ins(child->bj[j],cross[i]);
      ins(child->bj[j],uu); }
    memcpy(child->bj[a],st->all,sizeof child->bj[a]);
    for(int i=0;i<a;i++) ins(child->bj[a],cross[i]);
  }
  return 1;
}
static int dfs(int a,State *st,int *cand,int nc){
  if(a==TARGET) return 1;
  if(a+nc<TARGET) return 0;
  if(a>=3 && st->rank>=n) return 0;
  int nx[512];
  for(int i=0;i<nc;i++){
    if(a+(nc-i)<TARGET) break;
    int u=cand[i]; nodes++;
    State child;
    if(!extendable(a,st,u,&child)) continue;
    S[a]=u;
    if(a+1==TARGET) return 1;
    int m=0;
    for(int k=i+1;k<nc;k++) if(extendable(a+1,&child,cand[k],NULL)) nx[m++]=cand[k];
    if(dfs(a+1,&child,nx,m)) return 1;
  }
  return 0;
}
int main(int argc,char**argv){
  n=atoi(argv[1]); TARGET=atoi(argv[2]);
  NV=1<<(n-1); prod=malloc(sizeof(unsigned short)*NV*NV);
  FILE *lf=fopen(argv[3],"r"); u32 gval;
  while(fscanf(lf,"%u",&gval)==1){ g=gval;
    for(int x=0;x<NV;x++)for(int y=0;y<NV;y++) prod[x*NV+y]=mulmod(x,y);
    int cand[512],nc=0;
    State st; memset(&st,0,sizeof st);
    for(int v=1;v<NV;v++) if(extendable(0,&st,v,NULL)) cand[nc++]=v;
    nodes=0;
    int found=dfs(0,&st,cand,nc);
    printf("%d %u target%d %s nodes%ld",n,g,TARGET,found?"FOUND":"none",nodes);
    if(found) for(int i=0;i<TARGET;i++) printf(" %d",S[i]);
    printf("\n"); fflush(stdout);
  }
  return 0;}
```
