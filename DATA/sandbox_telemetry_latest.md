# sandbox_telemetry_parse — 2026-12-15 19:24:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2885693 lines=6329
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2814 |
| `process_role_sample` | 2814 |
| `store_fuse_start` | 691 |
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
| `chromeBrowserPssKb` | {'int': 2814} |
| `chromeGpuPssKb` | {'int': 2814} |
| `chromeOtherPssKb` | {'int': 2814} |
| `chromeProcesses` | {'int': 2814} |
| `chromeProfiles` | {'int': 2814} |
| `chromeRendererMaxPssKb` | {'int': 2814} |
| `chromeRendererPssKb` | {'int': 2814} |
| `chromeRenderers` | {'int': 2814} |
| `chromeTabs` | {'int': 2814} |
| `chromeTabsProbedProfiles` | {'int': 2814} |
| `chromeUtilityPssKb` | {'int': 2814} |
| `desktopPssKb` | {'int': 2814} |
| `hostPssKb` | {'int': 2814} |
| `kind` | {'str': 2814} |
| `memAvailableKb` | {'int': 2814} |
| `memTotalKb` | {'int': 2814} |
| `otherPssKb` | {'int': 2814} |
| `processes` | {'int': 2814} |
| `pssFallbackProcesses` | {'int': 2814} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2814} |
| `boundedLogPssKb` | {'int': 2814} |
| `boxNodeOtherPssKb` | {'int': 2814} |
| `cookiePersistPssKb` | {'int': 2814} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2814} |
| `execDaemonWindowProcesses` | {'int': 2814} |
| `execDaemonWindowPssKb` | {'int': 2814} |
| `kind` | {'str': 2814} |
| `playwrightServerPssKb` | {'int': 2814} |
| `playwrightWorkerPssKb` | {'int': 2814} |
| `sandHostPssKb` | {'int': 2814} |
| `sessionSyncPssKb` | {'int': 2814} |
| `supervisorPssKb` | {'int': 2814} |
| `uaGovernorPssKb` | {'int': 2814} |
| `unrecognizedNodeProcesses` | {'int': 2814} |
| `unrecognizedNodePssKb` | {'int': 2814} |
| `webBotAuthPssKb` | {'int': 2814} |
| `windowRouterPssKb` | {'int': 2814} |
| `xfcePanelPssKb` | {'int': 2814} |
| `xvfbPssKb` | {'int': 2814} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 691} |
| `kind` | {'str': 691} |
| `source` | {'str': 691} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2814 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
