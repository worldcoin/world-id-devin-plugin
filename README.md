# World ID for Devin

Connect your World ID to Devin to check your verification status, find benefits for verified humans, and sign in on participating sites. You can also ask Devin where to find an Orb.

## Install

Open **Customize → Plugins** in Devin, select **Myself**, then choose **Add plugin → From repository**. Enter `worldcoin/world-id-devin-plugin` and leave the subdirectory empty.

From Devin CLI, run:

```sh
devin plugins install worldcoin/world-id-devin-plugin
```

Start a new Devin session after installation. See the [Devin plugin guide](https://docs.devin.ai/product-guides/plugins) for shared installations.

## Connect your World ID

In Devin cloud, open **Customize → MCPs**, select the World ID server, and choose **Connect**. Each member authorizes their own account. For CLI sessions, run `devin mcp list` and use the listed World ID server name in the following command:

```sh
devin mcp login <server-name> --scopes world-id:read,world-id:sign-in
```

The plugin connects to `https://auth.world.org/mcp`. Account checks use the read scope. Signing a browser into a partner site also requires the sign-in scope.

## Try it

- “Check my World ID verification status.”
- “Are there any World ID discounts for this service?”
- “Help me claim this World ID benefit.”
- “Where can I verify my World ID at an Orb?”

## License

[Apache 2.0 with LLVM exception](LICENSE)
