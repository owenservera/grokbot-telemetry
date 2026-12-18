# sandbox_telemetry_parse — 2026-12-18 05:57:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5518255 lines=11969
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5381 |
| `process_role_sample` | 5381 |
| `store_fuse_start` | 1197 |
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
| `chromeBrowserPssKb` | {'int': 5381} |
| `chromeGpuPssKb` | {'int': 5381} |
| `chromeOtherPssKb` | {'int': 5381} |
| `chromeProcesses` | {'int': 5381} |
| `chromeProfiles` | {'int': 5381} |
| `chromeRendererMaxPssKb` | {'int': 5381} |
| `chromeRendererPssKb` | {'int': 5381} |
| `chromeRenderers` | {'int': 5381} |
| `chromeTabs` | {'int': 5381} |
| `chromeTabsProbedProfiles` | {'int': 5381} |
| `chromeUtilityPssKb` | {'int': 5381} |
| `desktopPssKb` | {'int': 5381} |
| `hostPssKb` | {'int': 5381} |
| `kind` | {'str': 5381} |
| `memAvailableKb` | {'int': 5381} |
| `memTotalKb` | {'int': 5381} |
| `otherPssKb` | {'int': 5381} |
| `processes` | {'int': 5381} |
| `pssFallbackProcesses` | {'int': 5381} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5381} |
| `boundedLogPssKb` | {'int': 5381} |
| `boxNodeOtherPssKb` | {'int': 5381} |
| `cookiePersistPssKb` | {'int': 5381} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5381} |
| `execDaemonWindowProcesses` | {'int': 5381} |
| `execDaemonWindowPssKb` | {'int': 5381} |
| `kind` | {'str': 5381} |
| `playwrightServerPssKb` | {'int': 5381} |
| `playwrightWorkerPssKb` | {'int': 5381} |
| `sandHostPssKb` | {'int': 5381} |
| `sessionSyncPssKb` | {'int': 5381} |
| `supervisorPssKb` | {'int': 5381} |
| `uaGovernorPssKb` | {'int': 5381} |
| `unrecognizedNodeProcesses` | {'int': 5381} |
| `unrecognizedNodePssKb` | {'int': 5381} |
| `webBotAuthPssKb` | {'int': 5381} |
| `windowRouterPssKb` | {'int': 5381} |
| `xfcePanelPssKb` | {'int': 5381} |
| `xvfbPssKb` | {'int': 5381} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1197} |
| `kind` | {'str': 1197} |
| `source` | {'str': 1197} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5381 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
