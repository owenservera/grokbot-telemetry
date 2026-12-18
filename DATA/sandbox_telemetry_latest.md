# sandbox_telemetry_parse — 2026-12-18 23:49:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6262242 lines=13591
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6108 |
| `process_role_sample` | 6108 |
| `store_fuse_start` | 1365 |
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
| `chromeBrowserPssKb` | {'int': 6108} |
| `chromeGpuPssKb` | {'int': 6108} |
| `chromeOtherPssKb` | {'int': 6108} |
| `chromeProcesses` | {'int': 6108} |
| `chromeProfiles` | {'int': 6108} |
| `chromeRendererMaxPssKb` | {'int': 6108} |
| `chromeRendererPssKb` | {'int': 6108} |
| `chromeRenderers` | {'int': 6108} |
| `chromeTabs` | {'int': 6108} |
| `chromeTabsProbedProfiles` | {'int': 6108} |
| `chromeUtilityPssKb` | {'int': 6108} |
| `desktopPssKb` | {'int': 6108} |
| `hostPssKb` | {'int': 6108} |
| `kind` | {'str': 6108} |
| `memAvailableKb` | {'int': 6108} |
| `memTotalKb` | {'int': 6108} |
| `otherPssKb` | {'int': 6108} |
| `processes` | {'int': 6108} |
| `pssFallbackProcesses` | {'int': 6108} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6108} |
| `boundedLogPssKb` | {'int': 6108} |
| `boxNodeOtherPssKb` | {'int': 6108} |
| `cookiePersistPssKb` | {'int': 6108} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6108} |
| `execDaemonWindowProcesses` | {'int': 6108} |
| `execDaemonWindowPssKb` | {'int': 6108} |
| `kind` | {'str': 6108} |
| `playwrightServerPssKb` | {'int': 6108} |
| `playwrightWorkerPssKb` | {'int': 6108} |
| `sandHostPssKb` | {'int': 6108} |
| `sessionSyncPssKb` | {'int': 6108} |
| `supervisorPssKb` | {'int': 6108} |
| `uaGovernorPssKb` | {'int': 6108} |
| `unrecognizedNodeProcesses` | {'int': 6108} |
| `unrecognizedNodePssKb` | {'int': 6108} |
| `webBotAuthPssKb` | {'int': 6108} |
| `windowRouterPssKb` | {'int': 6108} |
| `xfcePanelPssKb` | {'int': 6108} |
| `xvfbPssKb` | {'int': 6108} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1365} |
| `kind` | {'str': 1365} |
| `source` | {'str': 1365} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6108 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
