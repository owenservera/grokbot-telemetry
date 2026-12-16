# sandbox_telemetry_parse — 2026-12-16 18:09:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3888071 lines=8474
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3791 |
| `process_role_sample` | 3791 |
| `store_fuse_start` | 882 |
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
| `chromeBrowserPssKb` | {'int': 3791} |
| `chromeGpuPssKb` | {'int': 3791} |
| `chromeOtherPssKb` | {'int': 3791} |
| `chromeProcesses` | {'int': 3791} |
| `chromeProfiles` | {'int': 3791} |
| `chromeRendererMaxPssKb` | {'int': 3791} |
| `chromeRendererPssKb` | {'int': 3791} |
| `chromeRenderers` | {'int': 3791} |
| `chromeTabs` | {'int': 3791} |
| `chromeTabsProbedProfiles` | {'int': 3791} |
| `chromeUtilityPssKb` | {'int': 3791} |
| `desktopPssKb` | {'int': 3791} |
| `hostPssKb` | {'int': 3791} |
| `kind` | {'str': 3791} |
| `memAvailableKb` | {'int': 3791} |
| `memTotalKb` | {'int': 3791} |
| `otherPssKb` | {'int': 3791} |
| `processes` | {'int': 3791} |
| `pssFallbackProcesses` | {'int': 3791} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3791} |
| `boundedLogPssKb` | {'int': 3791} |
| `boxNodeOtherPssKb` | {'int': 3791} |
| `cookiePersistPssKb` | {'int': 3791} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3791} |
| `execDaemonWindowProcesses` | {'int': 3791} |
| `execDaemonWindowPssKb` | {'int': 3791} |
| `kind` | {'str': 3791} |
| `playwrightServerPssKb` | {'int': 3791} |
| `playwrightWorkerPssKb` | {'int': 3791} |
| `sandHostPssKb` | {'int': 3791} |
| `sessionSyncPssKb` | {'int': 3791} |
| `supervisorPssKb` | {'int': 3791} |
| `uaGovernorPssKb` | {'int': 3791} |
| `unrecognizedNodeProcesses` | {'int': 3791} |
| `unrecognizedNodePssKb` | {'int': 3791} |
| `webBotAuthPssKb` | {'int': 3791} |
| `windowRouterPssKb` | {'int': 3791} |
| `xfcePanelPssKb` | {'int': 3791} |
| `xvfbPssKb` | {'int': 3791} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 882} |
| `kind` | {'str': 882} |
| `source` | {'str': 882} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3791 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
