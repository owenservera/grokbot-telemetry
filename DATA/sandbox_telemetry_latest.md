# sandbox_telemetry_parse — 2026-12-17 10:54:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4659452 lines=10124
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4543 |
| `process_role_sample` | 4543 |
| `store_fuse_start` | 1028 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4543} |
| `chromeGpuPssKb` | {'int': 4543} |
| `chromeOtherPssKb` | {'int': 4543} |
| `chromeProcesses` | {'int': 4543} |
| `chromeProfiles` | {'int': 4543} |
| `chromeRendererMaxPssKb` | {'int': 4543} |
| `chromeRendererPssKb` | {'int': 4543} |
| `chromeRenderers` | {'int': 4543} |
| `chromeTabs` | {'int': 4543} |
| `chromeTabsProbedProfiles` | {'int': 4543} |
| `chromeUtilityPssKb` | {'int': 4543} |
| `desktopPssKb` | {'int': 4543} |
| `hostPssKb` | {'int': 4543} |
| `kind` | {'str': 4543} |
| `memAvailableKb` | {'int': 4543} |
| `memTotalKb` | {'int': 4543} |
| `otherPssKb` | {'int': 4543} |
| `processes` | {'int': 4543} |
| `pssFallbackProcesses` | {'int': 4543} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4543} |
| `boundedLogPssKb` | {'int': 4543} |
| `boxNodeOtherPssKb` | {'int': 4543} |
| `cookiePersistPssKb` | {'int': 4543} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4543} |
| `execDaemonWindowProcesses` | {'int': 4543} |
| `execDaemonWindowPssKb` | {'int': 4543} |
| `kind` | {'str': 4543} |
| `playwrightServerPssKb` | {'int': 4543} |
| `playwrightWorkerPssKb` | {'int': 4543} |
| `sandHostPssKb` | {'int': 4543} |
| `sessionSyncPssKb` | {'int': 4543} |
| `supervisorPssKb` | {'int': 4543} |
| `uaGovernorPssKb` | {'int': 4543} |
| `unrecognizedNodeProcesses` | {'int': 4543} |
| `unrecognizedNodePssKb` | {'int': 4543} |
| `webBotAuthPssKb` | {'int': 4543} |
| `windowRouterPssKb` | {'int': 4543} |
| `xfcePanelPssKb` | {'int': 4543} |
| `xvfbPssKb` | {'int': 4543} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1028} |
| `kind` | {'str': 1028} |
| `source` | {'str': 1028} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4543 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
