# sandbox_telemetry_parse — 2026-12-18 09:44:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5684657 lines=12328
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5544 |
| `process_role_sample` | 5544 |
| `store_fuse_start` | 1230 |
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
| `chromeBrowserPssKb` | {'int': 5544} |
| `chromeGpuPssKb` | {'int': 5544} |
| `chromeOtherPssKb` | {'int': 5544} |
| `chromeProcesses` | {'int': 5544} |
| `chromeProfiles` | {'int': 5544} |
| `chromeRendererMaxPssKb` | {'int': 5544} |
| `chromeRendererPssKb` | {'int': 5544} |
| `chromeRenderers` | {'int': 5544} |
| `chromeTabs` | {'int': 5544} |
| `chromeTabsProbedProfiles` | {'int': 5544} |
| `chromeUtilityPssKb` | {'int': 5544} |
| `desktopPssKb` | {'int': 5544} |
| `hostPssKb` | {'int': 5544} |
| `kind` | {'str': 5544} |
| `memAvailableKb` | {'int': 5544} |
| `memTotalKb` | {'int': 5544} |
| `otherPssKb` | {'int': 5544} |
| `processes` | {'int': 5544} |
| `pssFallbackProcesses` | {'int': 5544} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5544} |
| `boundedLogPssKb` | {'int': 5544} |
| `boxNodeOtherPssKb` | {'int': 5544} |
| `cookiePersistPssKb` | {'int': 5544} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5544} |
| `execDaemonWindowProcesses` | {'int': 5544} |
| `execDaemonWindowPssKb` | {'int': 5544} |
| `kind` | {'str': 5544} |
| `playwrightServerPssKb` | {'int': 5544} |
| `playwrightWorkerPssKb` | {'int': 5544} |
| `sandHostPssKb` | {'int': 5544} |
| `sessionSyncPssKb` | {'int': 5544} |
| `supervisorPssKb` | {'int': 5544} |
| `uaGovernorPssKb` | {'int': 5544} |
| `unrecognizedNodeProcesses` | {'int': 5544} |
| `unrecognizedNodePssKb` | {'int': 5544} |
| `webBotAuthPssKb` | {'int': 5544} |
| `windowRouterPssKb` | {'int': 5544} |
| `xfcePanelPssKb` | {'int': 5544} |
| `xvfbPssKb` | {'int': 5544} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1230} |
| `kind` | {'str': 1230} |
| `source` | {'str': 1230} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5544 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
