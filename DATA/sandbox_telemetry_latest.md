# sandbox_telemetry_parse — 2026-12-19 00:54:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6309251 lines=13693
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6154 |
| `process_role_sample` | 6154 |
| `store_fuse_start` | 1375 |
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
| `chromeBrowserPssKb` | {'int': 6154} |
| `chromeGpuPssKb` | {'int': 6154} |
| `chromeOtherPssKb` | {'int': 6154} |
| `chromeProcesses` | {'int': 6154} |
| `chromeProfiles` | {'int': 6154} |
| `chromeRendererMaxPssKb` | {'int': 6154} |
| `chromeRendererPssKb` | {'int': 6154} |
| `chromeRenderers` | {'int': 6154} |
| `chromeTabs` | {'int': 6154} |
| `chromeTabsProbedProfiles` | {'int': 6154} |
| `chromeUtilityPssKb` | {'int': 6154} |
| `desktopPssKb` | {'int': 6154} |
| `hostPssKb` | {'int': 6154} |
| `kind` | {'str': 6154} |
| `memAvailableKb` | {'int': 6154} |
| `memTotalKb` | {'int': 6154} |
| `otherPssKb` | {'int': 6154} |
| `processes` | {'int': 6154} |
| `pssFallbackProcesses` | {'int': 6154} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6154} |
| `boundedLogPssKb` | {'int': 6154} |
| `boxNodeOtherPssKb` | {'int': 6154} |
| `cookiePersistPssKb` | {'int': 6154} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6154} |
| `execDaemonWindowProcesses` | {'int': 6154} |
| `execDaemonWindowPssKb` | {'int': 6154} |
| `kind` | {'str': 6154} |
| `playwrightServerPssKb` | {'int': 6154} |
| `playwrightWorkerPssKb` | {'int': 6154} |
| `sandHostPssKb` | {'int': 6154} |
| `sessionSyncPssKb` | {'int': 6154} |
| `supervisorPssKb` | {'int': 6154} |
| `uaGovernorPssKb` | {'int': 6154} |
| `unrecognizedNodeProcesses` | {'int': 6154} |
| `unrecognizedNodePssKb` | {'int': 6154} |
| `webBotAuthPssKb` | {'int': 6154} |
| `windowRouterPssKb` | {'int': 6154} |
| `xfcePanelPssKb` | {'int': 6154} |
| `xvfbPssKb` | {'int': 6154} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1375} |
| `kind` | {'str': 1375} |
| `source` | {'str': 1375} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6154 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
