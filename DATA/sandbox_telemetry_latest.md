# sandbox_telemetry_parse — 2026-12-22 19:20:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7831257 lines=16989
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7640 |
| `process_role_sample` | 7640 |
| `store_fuse_start` | 1697 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7640} |
| `chromeGpuPssKb` | {'int': 7640} |
| `chromeOtherPssKb` | {'int': 7640} |
| `chromeProcesses` | {'int': 7640} |
| `chromeProfiles` | {'int': 7640} |
| `chromeRendererMaxPssKb` | {'int': 7640} |
| `chromeRendererPssKb` | {'int': 7640} |
| `chromeRenderers` | {'int': 7640} |
| `chromeTabs` | {'int': 7640} |
| `chromeTabsProbedProfiles` | {'int': 7640} |
| `chromeUtilityPssKb` | {'int': 7640} |
| `desktopPssKb` | {'int': 7640} |
| `hostPssKb` | {'int': 7640} |
| `kind` | {'str': 7640} |
| `memAvailableKb` | {'int': 7640} |
| `memTotalKb` | {'int': 7640} |
| `otherPssKb` | {'int': 7640} |
| `processes` | {'int': 7640} |
| `pssFallbackProcesses` | {'int': 7640} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7640} |
| `boundedLogPssKb` | {'int': 7640} |
| `boxNodeOtherPssKb` | {'int': 7640} |
| `cookiePersistPssKb` | {'int': 7640} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7640} |
| `execDaemonWindowProcesses` | {'int': 7640} |
| `execDaemonWindowPssKb` | {'int': 7640} |
| `kind` | {'str': 7640} |
| `playwrightServerPssKb` | {'int': 7640} |
| `playwrightWorkerPssKb` | {'int': 7640} |
| `sandHostPssKb` | {'int': 7640} |
| `sessionSyncPssKb` | {'int': 7640} |
| `supervisorPssKb` | {'int': 7640} |
| `uaGovernorPssKb` | {'int': 7640} |
| `unrecognizedNodeProcesses` | {'int': 7640} |
| `unrecognizedNodePssKb` | {'int': 7640} |
| `webBotAuthPssKb` | {'int': 7640} |
| `windowRouterPssKb` | {'int': 7640} |
| `xfcePanelPssKb` | {'int': 7640} |
| `xvfbPssKb` | {'int': 7640} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1697} |
| `kind` | {'str': 1697} |
| `source` | {'str': 1697} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7640 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
