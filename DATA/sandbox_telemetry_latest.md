# sandbox_telemetry_parse — 2026-12-19 01:47:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6349859 lines=13778
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6194 |
| `process_role_sample` | 6194 |
| `store_fuse_start` | 1380 |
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
| `chromeBrowserPssKb` | {'int': 6194} |
| `chromeGpuPssKb` | {'int': 6194} |
| `chromeOtherPssKb` | {'int': 6194} |
| `chromeProcesses` | {'int': 6194} |
| `chromeProfiles` | {'int': 6194} |
| `chromeRendererMaxPssKb` | {'int': 6194} |
| `chromeRendererPssKb` | {'int': 6194} |
| `chromeRenderers` | {'int': 6194} |
| `chromeTabs` | {'int': 6194} |
| `chromeTabsProbedProfiles` | {'int': 6194} |
| `chromeUtilityPssKb` | {'int': 6194} |
| `desktopPssKb` | {'int': 6194} |
| `hostPssKb` | {'int': 6194} |
| `kind` | {'str': 6194} |
| `memAvailableKb` | {'int': 6194} |
| `memTotalKb` | {'int': 6194} |
| `otherPssKb` | {'int': 6194} |
| `processes` | {'int': 6194} |
| `pssFallbackProcesses` | {'int': 6194} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6194} |
| `boundedLogPssKb` | {'int': 6194} |
| `boxNodeOtherPssKb` | {'int': 6194} |
| `cookiePersistPssKb` | {'int': 6194} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6194} |
| `execDaemonWindowProcesses` | {'int': 6194} |
| `execDaemonWindowPssKb` | {'int': 6194} |
| `kind` | {'str': 6194} |
| `playwrightServerPssKb` | {'int': 6194} |
| `playwrightWorkerPssKb` | {'int': 6194} |
| `sandHostPssKb` | {'int': 6194} |
| `sessionSyncPssKb` | {'int': 6194} |
| `supervisorPssKb` | {'int': 6194} |
| `uaGovernorPssKb` | {'int': 6194} |
| `unrecognizedNodeProcesses` | {'int': 6194} |
| `unrecognizedNodePssKb` | {'int': 6194} |
| `webBotAuthPssKb` | {'int': 6194} |
| `windowRouterPssKb` | {'int': 6194} |
| `xfcePanelPssKb` | {'int': 6194} |
| `xvfbPssKb` | {'int': 6194} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1380} |
| `kind` | {'str': 1380} |
| `source` | {'str': 1380} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6194 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
