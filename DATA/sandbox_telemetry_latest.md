# sandbox_telemetry_parse — 2026-12-16 20:34:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3997701 lines=8707
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3898 |
| `process_role_sample` | 3898 |
| `store_fuse_start` | 901 |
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
| `chromeBrowserPssKb` | {'int': 3898} |
| `chromeGpuPssKb` | {'int': 3898} |
| `chromeOtherPssKb` | {'int': 3898} |
| `chromeProcesses` | {'int': 3898} |
| `chromeProfiles` | {'int': 3898} |
| `chromeRendererMaxPssKb` | {'int': 3898} |
| `chromeRendererPssKb` | {'int': 3898} |
| `chromeRenderers` | {'int': 3898} |
| `chromeTabs` | {'int': 3898} |
| `chromeTabsProbedProfiles` | {'int': 3898} |
| `chromeUtilityPssKb` | {'int': 3898} |
| `desktopPssKb` | {'int': 3898} |
| `hostPssKb` | {'int': 3898} |
| `kind` | {'str': 3898} |
| `memAvailableKb` | {'int': 3898} |
| `memTotalKb` | {'int': 3898} |
| `otherPssKb` | {'int': 3898} |
| `processes` | {'int': 3898} |
| `pssFallbackProcesses` | {'int': 3898} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3898} |
| `boundedLogPssKb` | {'int': 3898} |
| `boxNodeOtherPssKb` | {'int': 3898} |
| `cookiePersistPssKb` | {'int': 3898} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3898} |
| `execDaemonWindowProcesses` | {'int': 3898} |
| `execDaemonWindowPssKb` | {'int': 3898} |
| `kind` | {'str': 3898} |
| `playwrightServerPssKb` | {'int': 3898} |
| `playwrightWorkerPssKb` | {'int': 3898} |
| `sandHostPssKb` | {'int': 3898} |
| `sessionSyncPssKb` | {'int': 3898} |
| `supervisorPssKb` | {'int': 3898} |
| `uaGovernorPssKb` | {'int': 3898} |
| `unrecognizedNodeProcesses` | {'int': 3898} |
| `unrecognizedNodePssKb` | {'int': 3898} |
| `webBotAuthPssKb` | {'int': 3898} |
| `windowRouterPssKb` | {'int': 3898} |
| `xfcePanelPssKb` | {'int': 3898} |
| `xvfbPssKb` | {'int': 3898} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 901} |
| `kind` | {'str': 901} |
| `source` | {'str': 901} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3898 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
