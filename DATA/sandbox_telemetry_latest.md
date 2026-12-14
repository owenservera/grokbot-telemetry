# sandbox_telemetry_parse — 2026-12-15 00:14:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2055007 lines=4523
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2006 |
| `process_role_sample` | 2006 |
| `store_fuse_start` | 503 |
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
| `chromeBrowserPssKb` | {'int': 2006} |
| `chromeGpuPssKb` | {'int': 2006} |
| `chromeOtherPssKb` | {'int': 2006} |
| `chromeProcesses` | {'int': 2006} |
| `chromeProfiles` | {'int': 2006} |
| `chromeRendererMaxPssKb` | {'int': 2006} |
| `chromeRendererPssKb` | {'int': 2006} |
| `chromeRenderers` | {'int': 2006} |
| `chromeTabs` | {'int': 2006} |
| `chromeTabsProbedProfiles` | {'int': 2006} |
| `chromeUtilityPssKb` | {'int': 2006} |
| `desktopPssKb` | {'int': 2006} |
| `hostPssKb` | {'int': 2006} |
| `kind` | {'str': 2006} |
| `memAvailableKb` | {'int': 2006} |
| `memTotalKb` | {'int': 2006} |
| `otherPssKb` | {'int': 2006} |
| `processes` | {'int': 2006} |
| `pssFallbackProcesses` | {'int': 2006} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2006} |
| `boundedLogPssKb` | {'int': 2006} |
| `boxNodeOtherPssKb` | {'int': 2006} |
| `cookiePersistPssKb` | {'int': 2006} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2006} |
| `execDaemonWindowProcesses` | {'int': 2006} |
| `execDaemonWindowPssKb` | {'int': 2006} |
| `kind` | {'str': 2006} |
| `playwrightServerPssKb` | {'int': 2006} |
| `playwrightWorkerPssKb` | {'int': 2006} |
| `sandHostPssKb` | {'int': 2006} |
| `sessionSyncPssKb` | {'int': 2006} |
| `supervisorPssKb` | {'int': 2006} |
| `uaGovernorPssKb` | {'int': 2006} |
| `unrecognizedNodeProcesses` | {'int': 2006} |
| `unrecognizedNodePssKb` | {'int': 2006} |
| `webBotAuthPssKb` | {'int': 2006} |
| `windowRouterPssKb` | {'int': 2006} |
| `xfcePanelPssKb` | {'int': 2006} |
| `xvfbPssKb` | {'int': 2006} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 503} |
| `kind` | {'str': 503} |
| `source` | {'str': 503} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2006 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
