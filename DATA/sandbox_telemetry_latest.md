# sandbox_telemetry_parse — 2026-12-18 12:36:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5804471 lines=12589
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5661 |
| `process_role_sample` | 5661 |
| `store_fuse_start` | 1257 |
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
| `chromeBrowserPssKb` | {'int': 5661} |
| `chromeGpuPssKb` | {'int': 5661} |
| `chromeOtherPssKb` | {'int': 5661} |
| `chromeProcesses` | {'int': 5661} |
| `chromeProfiles` | {'int': 5661} |
| `chromeRendererMaxPssKb` | {'int': 5661} |
| `chromeRendererPssKb` | {'int': 5661} |
| `chromeRenderers` | {'int': 5661} |
| `chromeTabs` | {'int': 5661} |
| `chromeTabsProbedProfiles` | {'int': 5661} |
| `chromeUtilityPssKb` | {'int': 5661} |
| `desktopPssKb` | {'int': 5661} |
| `hostPssKb` | {'int': 5661} |
| `kind` | {'str': 5661} |
| `memAvailableKb` | {'int': 5661} |
| `memTotalKb` | {'int': 5661} |
| `otherPssKb` | {'int': 5661} |
| `processes` | {'int': 5661} |
| `pssFallbackProcesses` | {'int': 5661} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5661} |
| `boundedLogPssKb` | {'int': 5661} |
| `boxNodeOtherPssKb` | {'int': 5661} |
| `cookiePersistPssKb` | {'int': 5661} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5661} |
| `execDaemonWindowProcesses` | {'int': 5661} |
| `execDaemonWindowPssKb` | {'int': 5661} |
| `kind` | {'str': 5661} |
| `playwrightServerPssKb` | {'int': 5661} |
| `playwrightWorkerPssKb` | {'int': 5661} |
| `sandHostPssKb` | {'int': 5661} |
| `sessionSyncPssKb` | {'int': 5661} |
| `supervisorPssKb` | {'int': 5661} |
| `uaGovernorPssKb` | {'int': 5661} |
| `unrecognizedNodeProcesses` | {'int': 5661} |
| `unrecognizedNodePssKb` | {'int': 5661} |
| `webBotAuthPssKb` | {'int': 5661} |
| `windowRouterPssKb` | {'int': 5661} |
| `xfcePanelPssKb` | {'int': 5661} |
| `xvfbPssKb` | {'int': 5661} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1257} |
| `kind` | {'str': 1257} |
| `source` | {'str': 1257} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5661 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
