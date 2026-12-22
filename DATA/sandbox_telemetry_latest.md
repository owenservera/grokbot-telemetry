# sandbox_telemetry_parse — 2026-12-22 13:19:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7587420 lines=16459
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7403 |
| `process_role_sample` | 7403 |
| `store_fuse_start` | 1641 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7403} |
| `chromeGpuPssKb` | {'int': 7403} |
| `chromeOtherPssKb` | {'int': 7403} |
| `chromeProcesses` | {'int': 7403} |
| `chromeProfiles` | {'int': 7403} |
| `chromeRendererMaxPssKb` | {'int': 7403} |
| `chromeRendererPssKb` | {'int': 7403} |
| `chromeRenderers` | {'int': 7403} |
| `chromeTabs` | {'int': 7403} |
| `chromeTabsProbedProfiles` | {'int': 7403} |
| `chromeUtilityPssKb` | {'int': 7403} |
| `desktopPssKb` | {'int': 7403} |
| `hostPssKb` | {'int': 7403} |
| `kind` | {'str': 7403} |
| `memAvailableKb` | {'int': 7403} |
| `memTotalKb` | {'int': 7403} |
| `otherPssKb` | {'int': 7403} |
| `processes` | {'int': 7403} |
| `pssFallbackProcesses` | {'int': 7403} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7403} |
| `boundedLogPssKb` | {'int': 7403} |
| `boxNodeOtherPssKb` | {'int': 7403} |
| `cookiePersistPssKb` | {'int': 7403} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7403} |
| `execDaemonWindowProcesses` | {'int': 7403} |
| `execDaemonWindowPssKb` | {'int': 7403} |
| `kind` | {'str': 7403} |
| `playwrightServerPssKb` | {'int': 7403} |
| `playwrightWorkerPssKb` | {'int': 7403} |
| `sandHostPssKb` | {'int': 7403} |
| `sessionSyncPssKb` | {'int': 7403} |
| `supervisorPssKb` | {'int': 7403} |
| `uaGovernorPssKb` | {'int': 7403} |
| `unrecognizedNodeProcesses` | {'int': 7403} |
| `unrecognizedNodePssKb` | {'int': 7403} |
| `webBotAuthPssKb` | {'int': 7403} |
| `windowRouterPssKb` | {'int': 7403} |
| `xfcePanelPssKb` | {'int': 7403} |
| `xvfbPssKb` | {'int': 7403} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1641} |
| `kind` | {'str': 1641} |
| `source` | {'str': 1641} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7403 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
