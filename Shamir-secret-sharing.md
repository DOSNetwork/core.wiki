# Code
  https://github.com/DOSNetwork/core-lib/blob/dev_dkg/share/poly.go
# API
    (secret,n,t)          -> NewPriPoly    -> coeffs[0..t-1]
    (secret shares[],n,t) -> RecoverSecret -> secret
# Example
    import (
        "github.com/DOSNetwork/core-lib/suites"
        "github.com/DOSNetwork/core-lib/share"
    )
    var suite = suites.MustFind("bn256")
    n := 10
    t := n/2 + 1
    secret := suite.Scalar().Pick(suite.RandomStream())
    priPoly := share.NewPriPoly(suite, t, nil, suite.RandomStream())
    shares := priPoly.Shares(n)
    //share.RecoverSecret chose t non-empty or positive value out of n to rebuild the secret
    recovered, err := share.RecoverSecret(suite, shares, t, n)
    //recovered == secret

# Good Article
  [WIKI-Shamir's Secret Sharing](https://en.wikipedia.org/wiki/Shamir%27s_Secret_Sharing)

  [Secret Sharing and Threshold Signatures with BLS](https://blog.dash.org/secret-sharing-and-threshold-signatures-with-bls-954d1587b5f)

  [Berkeley lecture - Secret sharing](https://people.eecs.berkeley.edu/~daw/teaching/cs276-s04/22.pdf)
# Paper
  How to Share a sSecret
  Paper : How to Share a Secret