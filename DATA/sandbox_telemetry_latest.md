# sandbox_telemetry_parse — 2026-12-19 01:13:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6318525 lines=13714
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6163 |
| `process_role_sample` | 6163 |
| `store_fuse_start` | 1378 |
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
| `chromeBrowserPssKb` | {'int': 6163} |
| `chromeGpuPssKb` | {'int': 6163} |
| `chromeOtherPssKb` | {'int': 6163} |
| `chromeProcesses` | {'int': 6163} |
| `chromeProfiles` | {'int': 6163} |
| `chromeRendererMaxPssKb` | {'int': 6163} |
| `chromeRendererPssKb` | {'int': 6163} |
| `chromeRenderers` | {'int': 6163} |
| `chromeTabs` | {'int': 6163} |
| `chromeTabsProbedProfiles` | {'int': 6163} |
| `chromeUtilityPssKb` | {'int': 6163} |
| `desktopPssKb` | {'int': 6163} |
| `hostPssKb` | {'int': 6163} |
| `kind` | {'str': 6163} |
| `memAvailableKb` | {'int': 6163} |
| `memTotalKb` | {'int': 6163} |
| `otherPssKb` | {'int': 6163} |
| `processes` | {'int': 6163} |
| `pssFallbackProcesses` | {'int': 6163} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6163} |
| `boundedLogPssKb` | {'int': 6163} |
| `boxNodeOtherPssKb` | {'int': 6163} |
| `cookiePersistPssKb` | {'int': 6163} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6163} |
| `execDaemonWindowProcesses` | {'int': 6163} |
| `execDaemonWindowPssKb` | {'int': 6163} |
| `kind` | {'str': 6163} |
| `playwrightServerPssKb` | {'int': 6163} |
| `playwrightWorkerPssKb` | {'int': 6163} |
| `sandHostPssKb` | {'int': 6163} |
| `sessionSyncPssKb` | {'int': 6163} |
| `supervisorPssKb` | {'int': 6163} |
| `uaGovernorPssKb` | {'int': 6163} |
| `unrecognizedNodeProcesses` | {'int': 6163} |
| `unrecognizedNodePssKb` | {'int': 6163} |
| `webBotAuthPssKb` | {'int': 6163} |
| `windowRouterPssKb` | {'int': 6163} |
| `xfcePanelPssKb` | {'int': 6163} |
| `xvfbPssKb` | {'int': 6163} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1378} |
| `kind` | {'str': 1378} |
| `source` | {'str': 1378} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6163 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
