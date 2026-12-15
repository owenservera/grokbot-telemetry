# sandbox_telemetry_parse — 2026-12-15 15:27:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2713747 lines=5954
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2647 |
| `process_role_sample` | 2647 |
| `store_fuse_start` | 652 |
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
| `chromeBrowserPssKb` | {'int': 2647} |
| `chromeGpuPssKb` | {'int': 2647} |
| `chromeOtherPssKb` | {'int': 2647} |
| `chromeProcesses` | {'int': 2647} |
| `chromeProfiles` | {'int': 2647} |
| `chromeRendererMaxPssKb` | {'int': 2647} |
| `chromeRendererPssKb` | {'int': 2647} |
| `chromeRenderers` | {'int': 2647} |
| `chromeTabs` | {'int': 2647} |
| `chromeTabsProbedProfiles` | {'int': 2647} |
| `chromeUtilityPssKb` | {'int': 2647} |
| `desktopPssKb` | {'int': 2647} |
| `hostPssKb` | {'int': 2647} |
| `kind` | {'str': 2647} |
| `memAvailableKb` | {'int': 2647} |
| `memTotalKb` | {'int': 2647} |
| `otherPssKb` | {'int': 2647} |
| `processes` | {'int': 2647} |
| `pssFallbackProcesses` | {'int': 2647} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2647} |
| `boundedLogPssKb` | {'int': 2647} |
| `boxNodeOtherPssKb` | {'int': 2647} |
| `cookiePersistPssKb` | {'int': 2647} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2647} |
| `execDaemonWindowProcesses` | {'int': 2647} |
| `execDaemonWindowPssKb` | {'int': 2647} |
| `kind` | {'str': 2647} |
| `playwrightServerPssKb` | {'int': 2647} |
| `playwrightWorkerPssKb` | {'int': 2647} |
| `sandHostPssKb` | {'int': 2647} |
| `sessionSyncPssKb` | {'int': 2647} |
| `supervisorPssKb` | {'int': 2647} |
| `uaGovernorPssKb` | {'int': 2647} |
| `unrecognizedNodeProcesses` | {'int': 2647} |
| `unrecognizedNodePssKb` | {'int': 2647} |
| `webBotAuthPssKb` | {'int': 2647} |
| `windowRouterPssKb` | {'int': 2647} |
| `xfcePanelPssKb` | {'int': 2647} |
| `xvfbPssKb` | {'int': 2647} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 652} |
| `kind` | {'str': 652} |
| `source` | {'str': 652} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2647 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
