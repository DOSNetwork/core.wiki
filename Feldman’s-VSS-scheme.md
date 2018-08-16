# Code
  https://github.com/DOSNetwork/core-lib/blob/dev_dkg/share/poly.go
# API
               pubPoly := NewPriPoly.Commit  -> commitments
    (share) -> pubPoly.Check                 -> boolean
# Example
`    import (`
        `"github.com/DOSNetwork/core-lib/suites"`
        `"github.com/DOSNetwork/core-lib/share"`
    `)`
    `var suite = suites.MustFind("bn256")`
    `n := 10`
    `t := n/2 + 1`
    `priPoly := share.NewPriPoly(suite, t, nil, suite.RandomStream())`
    `shares := priPoly.Shares(n)`
    `pubPoly := priPoly.Commit(nil)`
    `for i, share := range priShares {`
        `if !pubPoly.Check(share) {`
            `fmt.Printf("private share %v not valid with respect to the public commitment polynomial\n", i)`
    `}`
# Good Article
  [WIKI-Verifiable Secret Sharing](https://en.wikipedia.org/wiki/Verifiable_secret_sharing#Feldman.E2.80.99s_scheme)

  [Understanding Feldman's VSS with a simple example](https://crypto.stackexchange.com/questions/6637/understanding-feldmans-vss-with-a-simple-example)

# Paper
  How to Share a sSecret
  Paper : [A Practical (Non-interactive) Publicly Verifiable
Secret Sharing Scheme](https://eprint.iacr.org/2010/495.pdf)