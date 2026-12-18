# sandbox_telemetry_parse — 2026-12-18 21:29:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6160955 lines=13370
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6009 |
| `process_role_sample` | 6009 |
| `store_fuse_start` | 1342 |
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
| `chromeBrowserPssKb` | {'int': 6009} |
| `chromeGpuPssKb` | {'int': 6009} |
| `chromeOtherPssKb` | {'int': 6009} |
| `chromeProcesses` | {'int': 6009} |
| `chromeProfiles` | {'int': 6009} |
| `chromeRendererMaxPssKb` | {'int': 6009} |
| `chromeRendererPssKb` | {'int': 6009} |
| `chromeRenderers` | {'int': 6009} |
| `chromeTabs` | {'int': 6009} |
| `chromeTabsProbedProfiles` | {'int': 6009} |
| `chromeUtilityPssKb` | {'int': 6009} |
| `desktopPssKb` | {'int': 6009} |
| `hostPssKb` | {'int': 6009} |
| `kind` | {'str': 6009} |
| `memAvailableKb` | {'int': 6009} |
| `memTotalKb` | {'int': 6009} |
| `otherPssKb` | {'int': 6009} |
| `processes` | {'int': 6009} |
| `pssFallbackProcesses` | {'int': 6009} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6009} |
| `boundedLogPssKb` | {'int': 6009} |
| `boxNodeOtherPssKb` | {'int': 6009} |
| `cookiePersistPssKb` | {'int': 6009} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6009} |
| `execDaemonWindowProcesses` | {'int': 6009} |
| `execDaemonWindowPssKb` | {'int': 6009} |
| `kind` | {'str': 6009} |
| `playwrightServerPssKb` | {'int': 6009} |
| `playwrightWorkerPssKb` | {'int': 6009} |
| `sandHostPssKb` | {'int': 6009} |
| `sessionSyncPssKb` | {'int': 6009} |
| `supervisorPssKb` | {'int': 6009} |
| `uaGovernorPssKb` | {'int': 6009} |
| `unrecognizedNodeProcesses` | {'int': 6009} |
| `unrecognizedNodePssKb` | {'int': 6009} |
| `webBotAuthPssKb` | {'int': 6009} |
| `windowRouterPssKb` | {'int': 6009} |
| `xfcePanelPssKb` | {'int': 6009} |
| `xvfbPssKb` | {'int': 6009} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1342} |
| `kind` | {'str': 1342} |
| `source` | {'str': 1342} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6009 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
