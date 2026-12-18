# sandbox_telemetry_parse — 2026-12-18 06:18:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5528610 lines=11993
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5391 |
| `process_role_sample` | 5391 |
| `store_fuse_start` | 1201 |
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
| `chromeBrowserPssKb` | {'int': 5391} |
| `chromeGpuPssKb` | {'int': 5391} |
| `chromeOtherPssKb` | {'int': 5391} |
| `chromeProcesses` | {'int': 5391} |
| `chromeProfiles` | {'int': 5391} |
| `chromeRendererMaxPssKb` | {'int': 5391} |
| `chromeRendererPssKb` | {'int': 5391} |
| `chromeRenderers` | {'int': 5391} |
| `chromeTabs` | {'int': 5391} |
| `chromeTabsProbedProfiles` | {'int': 5391} |
| `chromeUtilityPssKb` | {'int': 5391} |
| `desktopPssKb` | {'int': 5391} |
| `hostPssKb` | {'int': 5391} |
| `kind` | {'str': 5391} |
| `memAvailableKb` | {'int': 5391} |
| `memTotalKb` | {'int': 5391} |
| `otherPssKb` | {'int': 5391} |
| `processes` | {'int': 5391} |
| `pssFallbackProcesses` | {'int': 5391} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5391} |
| `boundedLogPssKb` | {'int': 5391} |
| `boxNodeOtherPssKb` | {'int': 5391} |
| `cookiePersistPssKb` | {'int': 5391} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5391} |
| `execDaemonWindowProcesses` | {'int': 5391} |
| `execDaemonWindowPssKb` | {'int': 5391} |
| `kind` | {'str': 5391} |
| `playwrightServerPssKb` | {'int': 5391} |
| `playwrightWorkerPssKb` | {'int': 5391} |
| `sandHostPssKb` | {'int': 5391} |
| `sessionSyncPssKb` | {'int': 5391} |
| `supervisorPssKb` | {'int': 5391} |
| `uaGovernorPssKb` | {'int': 5391} |
| `unrecognizedNodeProcesses` | {'int': 5391} |
| `unrecognizedNodePssKb` | {'int': 5391} |
| `webBotAuthPssKb` | {'int': 5391} |
| `windowRouterPssKb` | {'int': 5391} |
| `xfcePanelPssKb` | {'int': 5391} |
| `xvfbPssKb` | {'int': 5391} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1201} |
| `kind` | {'str': 1201} |
| `source` | {'str': 1201} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5391 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
