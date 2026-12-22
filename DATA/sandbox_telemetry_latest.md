# sandbox_telemetry_parse — 2026-12-22 19:24:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7835304 lines=16997
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7644 |
| `process_role_sample` | 7644 |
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
| `chromeBrowserPssKb` | {'int': 7644} |
| `chromeGpuPssKb` | {'int': 7644} |
| `chromeOtherPssKb` | {'int': 7644} |
| `chromeProcesses` | {'int': 7644} |
| `chromeProfiles` | {'int': 7644} |
| `chromeRendererMaxPssKb` | {'int': 7644} |
| `chromeRendererPssKb` | {'int': 7644} |
| `chromeRenderers` | {'int': 7644} |
| `chromeTabs` | {'int': 7644} |
| `chromeTabsProbedProfiles` | {'int': 7644} |
| `chromeUtilityPssKb` | {'int': 7644} |
| `desktopPssKb` | {'int': 7644} |
| `hostPssKb` | {'int': 7644} |
| `kind` | {'str': 7644} |
| `memAvailableKb` | {'int': 7644} |
| `memTotalKb` | {'int': 7644} |
| `otherPssKb` | {'int': 7644} |
| `processes` | {'int': 7644} |
| `pssFallbackProcesses` | {'int': 7644} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7644} |
| `boundedLogPssKb` | {'int': 7644} |
| `boxNodeOtherPssKb` | {'int': 7644} |
| `cookiePersistPssKb` | {'int': 7644} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7644} |
| `execDaemonWindowProcesses` | {'int': 7644} |
| `execDaemonWindowPssKb` | {'int': 7644} |
| `kind` | {'str': 7644} |
| `playwrightServerPssKb` | {'int': 7644} |
| `playwrightWorkerPssKb` | {'int': 7644} |
| `sandHostPssKb` | {'int': 7644} |
| `sessionSyncPssKb` | {'int': 7644} |
| `supervisorPssKb` | {'int': 7644} |
| `uaGovernorPssKb` | {'int': 7644} |
| `unrecognizedNodeProcesses` | {'int': 7644} |
| `unrecognizedNodePssKb` | {'int': 7644} |
| `webBotAuthPssKb` | {'int': 7644} |
| `windowRouterPssKb` | {'int': 7644} |
| `xfcePanelPssKb` | {'int': 7644} |
| `xvfbPssKb` | {'int': 7644} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1697} |
| `kind` | {'str': 1697} |
| `source` | {'str': 1697} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7644 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
