# sandbox_telemetry_parse — 2026-12-18 19:01:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6058956 lines=13151
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5909 |
| `process_role_sample` | 5909 |
| `store_fuse_start` | 1323 |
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
| `chromeBrowserPssKb` | {'int': 5909} |
| `chromeGpuPssKb` | {'int': 5909} |
| `chromeOtherPssKb` | {'int': 5909} |
| `chromeProcesses` | {'int': 5909} |
| `chromeProfiles` | {'int': 5909} |
| `chromeRendererMaxPssKb` | {'int': 5909} |
| `chromeRendererPssKb` | {'int': 5909} |
| `chromeRenderers` | {'int': 5909} |
| `chromeTabs` | {'int': 5909} |
| `chromeTabsProbedProfiles` | {'int': 5909} |
| `chromeUtilityPssKb` | {'int': 5909} |
| `desktopPssKb` | {'int': 5909} |
| `hostPssKb` | {'int': 5909} |
| `kind` | {'str': 5909} |
| `memAvailableKb` | {'int': 5909} |
| `memTotalKb` | {'int': 5909} |
| `otherPssKb` | {'int': 5909} |
| `processes` | {'int': 5909} |
| `pssFallbackProcesses` | {'int': 5909} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5909} |
| `boundedLogPssKb` | {'int': 5909} |
| `boxNodeOtherPssKb` | {'int': 5909} |
| `cookiePersistPssKb` | {'int': 5909} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5909} |
| `execDaemonWindowProcesses` | {'int': 5909} |
| `execDaemonWindowPssKb` | {'int': 5909} |
| `kind` | {'str': 5909} |
| `playwrightServerPssKb` | {'int': 5909} |
| `playwrightWorkerPssKb` | {'int': 5909} |
| `sandHostPssKb` | {'int': 5909} |
| `sessionSyncPssKb` | {'int': 5909} |
| `supervisorPssKb` | {'int': 5909} |
| `uaGovernorPssKb` | {'int': 5909} |
| `unrecognizedNodeProcesses` | {'int': 5909} |
| `unrecognizedNodePssKb` | {'int': 5909} |
| `webBotAuthPssKb` | {'int': 5909} |
| `windowRouterPssKb` | {'int': 5909} |
| `xfcePanelPssKb` | {'int': 5909} |
| `xvfbPssKb` | {'int': 5909} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1323} |
| `kind` | {'str': 1323} |
| `source` | {'str': 1323} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5909 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
