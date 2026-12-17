# sandbox_telemetry_parse — 2026-12-17 02:30:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4275726 lines=9302
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4169 |
| `process_role_sample` | 4169 |
| `store_fuse_start` | 954 |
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
| `chromeBrowserPssKb` | {'int': 4169} |
| `chromeGpuPssKb` | {'int': 4169} |
| `chromeOtherPssKb` | {'int': 4169} |
| `chromeProcesses` | {'int': 4169} |
| `chromeProfiles` | {'int': 4169} |
| `chromeRendererMaxPssKb` | {'int': 4169} |
| `chromeRendererPssKb` | {'int': 4169} |
| `chromeRenderers` | {'int': 4169} |
| `chromeTabs` | {'int': 4169} |
| `chromeTabsProbedProfiles` | {'int': 4169} |
| `chromeUtilityPssKb` | {'int': 4169} |
| `desktopPssKb` | {'int': 4169} |
| `hostPssKb` | {'int': 4169} |
| `kind` | {'str': 4169} |
| `memAvailableKb` | {'int': 4169} |
| `memTotalKb` | {'int': 4169} |
| `otherPssKb` | {'int': 4169} |
| `processes` | {'int': 4169} |
| `pssFallbackProcesses` | {'int': 4169} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4169} |
| `boundedLogPssKb` | {'int': 4169} |
| `boxNodeOtherPssKb` | {'int': 4169} |
| `cookiePersistPssKb` | {'int': 4169} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4169} |
| `execDaemonWindowProcesses` | {'int': 4169} |
| `execDaemonWindowPssKb` | {'int': 4169} |
| `kind` | {'str': 4169} |
| `playwrightServerPssKb` | {'int': 4169} |
| `playwrightWorkerPssKb` | {'int': 4169} |
| `sandHostPssKb` | {'int': 4169} |
| `sessionSyncPssKb` | {'int': 4169} |
| `supervisorPssKb` | {'int': 4169} |
| `uaGovernorPssKb` | {'int': 4169} |
| `unrecognizedNodeProcesses` | {'int': 4169} |
| `unrecognizedNodePssKb` | {'int': 4169} |
| `webBotAuthPssKb` | {'int': 4169} |
| `windowRouterPssKb` | {'int': 4169} |
| `xfcePanelPssKb` | {'int': 4169} |
| `xvfbPssKb` | {'int': 4169} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 954} |
| `kind` | {'str': 954} |
| `source` | {'str': 954} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4169 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
