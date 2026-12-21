# sandbox_telemetry_parse — 2026-12-21 18:40:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6811782 lines=14772
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6646 |
| `process_role_sample` | 6646 |
| `store_fuse_start` | 1468 |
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
| `chromeBrowserPssKb` | {'int': 6646} |
| `chromeGpuPssKb` | {'int': 6646} |
| `chromeOtherPssKb` | {'int': 6646} |
| `chromeProcesses` | {'int': 6646} |
| `chromeProfiles` | {'int': 6646} |
| `chromeRendererMaxPssKb` | {'int': 6646} |
| `chromeRendererPssKb` | {'int': 6646} |
| `chromeRenderers` | {'int': 6646} |
| `chromeTabs` | {'int': 6646} |
| `chromeTabsProbedProfiles` | {'int': 6646} |
| `chromeUtilityPssKb` | {'int': 6646} |
| `desktopPssKb` | {'int': 6646} |
| `hostPssKb` | {'int': 6646} |
| `kind` | {'str': 6646} |
| `memAvailableKb` | {'int': 6646} |
| `memTotalKb` | {'int': 6646} |
| `otherPssKb` | {'int': 6646} |
| `processes` | {'int': 6646} |
| `pssFallbackProcesses` | {'int': 6646} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6646} |
| `boundedLogPssKb` | {'int': 6646} |
| `boxNodeOtherPssKb` | {'int': 6646} |
| `cookiePersistPssKb` | {'int': 6646} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6646} |
| `execDaemonWindowProcesses` | {'int': 6646} |
| `execDaemonWindowPssKb` | {'int': 6646} |
| `kind` | {'str': 6646} |
| `playwrightServerPssKb` | {'int': 6646} |
| `playwrightWorkerPssKb` | {'int': 6646} |
| `sandHostPssKb` | {'int': 6646} |
| `sessionSyncPssKb` | {'int': 6646} |
| `supervisorPssKb` | {'int': 6646} |
| `uaGovernorPssKb` | {'int': 6646} |
| `unrecognizedNodeProcesses` | {'int': 6646} |
| `unrecognizedNodePssKb` | {'int': 6646} |
| `webBotAuthPssKb` | {'int': 6646} |
| `windowRouterPssKb` | {'int': 6646} |
| `xfcePanelPssKb` | {'int': 6646} |
| `xvfbPssKb` | {'int': 6646} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1468} |
| `kind` | {'str': 1468} |
| `source` | {'str': 1468} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6646 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
