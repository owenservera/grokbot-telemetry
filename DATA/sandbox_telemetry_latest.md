# sandbox_telemetry_parse — 2026-12-17 16:14:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4909027 lines=10662
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4786 |
| `process_role_sample` | 4786 |
| `store_fuse_start` | 1080 |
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
| `chromeBrowserPssKb` | {'int': 4786} |
| `chromeGpuPssKb` | {'int': 4786} |
| `chromeOtherPssKb` | {'int': 4786} |
| `chromeProcesses` | {'int': 4786} |
| `chromeProfiles` | {'int': 4786} |
| `chromeRendererMaxPssKb` | {'int': 4786} |
| `chromeRendererPssKb` | {'int': 4786} |
| `chromeRenderers` | {'int': 4786} |
| `chromeTabs` | {'int': 4786} |
| `chromeTabsProbedProfiles` | {'int': 4786} |
| `chromeUtilityPssKb` | {'int': 4786} |
| `desktopPssKb` | {'int': 4786} |
| `hostPssKb` | {'int': 4786} |
| `kind` | {'str': 4786} |
| `memAvailableKb` | {'int': 4786} |
| `memTotalKb` | {'int': 4786} |
| `otherPssKb` | {'int': 4786} |
| `processes` | {'int': 4786} |
| `pssFallbackProcesses` | {'int': 4786} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4786} |
| `boundedLogPssKb` | {'int': 4786} |
| `boxNodeOtherPssKb` | {'int': 4786} |
| `cookiePersistPssKb` | {'int': 4786} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4786} |
| `execDaemonWindowProcesses` | {'int': 4786} |
| `execDaemonWindowPssKb` | {'int': 4786} |
| `kind` | {'str': 4786} |
| `playwrightServerPssKb` | {'int': 4786} |
| `playwrightWorkerPssKb` | {'int': 4786} |
| `sandHostPssKb` | {'int': 4786} |
| `sessionSyncPssKb` | {'int': 4786} |
| `supervisorPssKb` | {'int': 4786} |
| `uaGovernorPssKb` | {'int': 4786} |
| `unrecognizedNodeProcesses` | {'int': 4786} |
| `unrecognizedNodePssKb` | {'int': 4786} |
| `webBotAuthPssKb` | {'int': 4786} |
| `windowRouterPssKb` | {'int': 4786} |
| `xfcePanelPssKb` | {'int': 4786} |
| `xvfbPssKb` | {'int': 4786} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1080} |
| `kind` | {'str': 1080} |
| `source` | {'str': 1080} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4786 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
