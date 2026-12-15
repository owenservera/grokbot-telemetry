# sandbox_telemetry_parse — 2026-12-15 12:56:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2606887 lines=5722
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2543 |
| `process_role_sample` | 2543 |
| `store_fuse_start` | 628 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 2543} |
| `chromeGpuPssKb` | {'int': 2543} |
| `chromeOtherPssKb` | {'int': 2543} |
| `chromeProcesses` | {'int': 2543} |
| `chromeProfiles` | {'int': 2543} |
| `chromeRendererMaxPssKb` | {'int': 2543} |
| `chromeRendererPssKb` | {'int': 2543} |
| `chromeRenderers` | {'int': 2543} |
| `chromeTabs` | {'int': 2543} |
| `chromeTabsProbedProfiles` | {'int': 2543} |
| `chromeUtilityPssKb` | {'int': 2543} |
| `desktopPssKb` | {'int': 2543} |
| `hostPssKb` | {'int': 2543} |
| `kind` | {'str': 2543} |
| `memAvailableKb` | {'int': 2543} |
| `memTotalKb` | {'int': 2543} |
| `otherPssKb` | {'int': 2543} |
| `processes` | {'int': 2543} |
| `pssFallbackProcesses` | {'int': 2543} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2543} |
| `boundedLogPssKb` | {'int': 2543} |
| `boxNodeOtherPssKb` | {'int': 2543} |
| `cookiePersistPssKb` | {'int': 2543} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2543} |
| `execDaemonWindowProcesses` | {'int': 2543} |
| `execDaemonWindowPssKb` | {'int': 2543} |
| `kind` | {'str': 2543} |
| `playwrightServerPssKb` | {'int': 2543} |
| `playwrightWorkerPssKb` | {'int': 2543} |
| `sandHostPssKb` | {'int': 2543} |
| `sessionSyncPssKb` | {'int': 2543} |
| `supervisorPssKb` | {'int': 2543} |
| `uaGovernorPssKb` | {'int': 2543} |
| `unrecognizedNodeProcesses` | {'int': 2543} |
| `unrecognizedNodePssKb` | {'int': 2543} |
| `webBotAuthPssKb` | {'int': 2543} |
| `windowRouterPssKb` | {'int': 2543} |
| `xfcePanelPssKb` | {'int': 2543} |
| `xvfbPssKb` | {'int': 2543} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 628} |
| `kind` | {'str': 628} |
| `source` | {'str': 628} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2543 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
