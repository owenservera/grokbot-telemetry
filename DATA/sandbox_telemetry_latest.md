# sandbox_telemetry_parse — 2026-12-15 07:28:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2374162 lines=5211
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2317 |
| `process_role_sample` | 2317 |
| `store_fuse_start` | 569 |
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
| `chromeBrowserPssKb` | {'int': 2317} |
| `chromeGpuPssKb` | {'int': 2317} |
| `chromeOtherPssKb` | {'int': 2317} |
| `chromeProcesses` | {'int': 2317} |
| `chromeProfiles` | {'int': 2317} |
| `chromeRendererMaxPssKb` | {'int': 2317} |
| `chromeRendererPssKb` | {'int': 2317} |
| `chromeRenderers` | {'int': 2317} |
| `chromeTabs` | {'int': 2317} |
| `chromeTabsProbedProfiles` | {'int': 2317} |
| `chromeUtilityPssKb` | {'int': 2317} |
| `desktopPssKb` | {'int': 2317} |
| `hostPssKb` | {'int': 2317} |
| `kind` | {'str': 2317} |
| `memAvailableKb` | {'int': 2317} |
| `memTotalKb` | {'int': 2317} |
| `otherPssKb` | {'int': 2317} |
| `processes` | {'int': 2317} |
| `pssFallbackProcesses` | {'int': 2317} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2317} |
| `boundedLogPssKb` | {'int': 2317} |
| `boxNodeOtherPssKb` | {'int': 2317} |
| `cookiePersistPssKb` | {'int': 2317} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2317} |
| `execDaemonWindowProcesses` | {'int': 2317} |
| `execDaemonWindowPssKb` | {'int': 2317} |
| `kind` | {'str': 2317} |
| `playwrightServerPssKb` | {'int': 2317} |
| `playwrightWorkerPssKb` | {'int': 2317} |
| `sandHostPssKb` | {'int': 2317} |
| `sessionSyncPssKb` | {'int': 2317} |
| `supervisorPssKb` | {'int': 2317} |
| `uaGovernorPssKb` | {'int': 2317} |
| `unrecognizedNodeProcesses` | {'int': 2317} |
| `unrecognizedNodePssKb` | {'int': 2317} |
| `webBotAuthPssKb` | {'int': 2317} |
| `windowRouterPssKb` | {'int': 2317} |
| `xfcePanelPssKb` | {'int': 2317} |
| `xvfbPssKb` | {'int': 2317} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 569} |
| `kind` | {'str': 569} |
| `source` | {'str': 569} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2317 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
