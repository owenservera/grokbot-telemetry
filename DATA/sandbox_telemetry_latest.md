# sandbox_telemetry_parse — 2026-12-16 12:06:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3605647 lines=7878
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3515 |
| `process_role_sample` | 3515 |
| `store_fuse_start` | 838 |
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
| `chromeBrowserPssKb` | {'int': 3515} |
| `chromeGpuPssKb` | {'int': 3515} |
| `chromeOtherPssKb` | {'int': 3515} |
| `chromeProcesses` | {'int': 3515} |
| `chromeProfiles` | {'int': 3515} |
| `chromeRendererMaxPssKb` | {'int': 3515} |
| `chromeRendererPssKb` | {'int': 3515} |
| `chromeRenderers` | {'int': 3515} |
| `chromeTabs` | {'int': 3515} |
| `chromeTabsProbedProfiles` | {'int': 3515} |
| `chromeUtilityPssKb` | {'int': 3515} |
| `desktopPssKb` | {'int': 3515} |
| `hostPssKb` | {'int': 3515} |
| `kind` | {'str': 3515} |
| `memAvailableKb` | {'int': 3515} |
| `memTotalKb` | {'int': 3515} |
| `otherPssKb` | {'int': 3515} |
| `processes` | {'int': 3515} |
| `pssFallbackProcesses` | {'int': 3515} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3515} |
| `boundedLogPssKb` | {'int': 3515} |
| `boxNodeOtherPssKb` | {'int': 3515} |
| `cookiePersistPssKb` | {'int': 3515} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3515} |
| `execDaemonWindowProcesses` | {'int': 3515} |
| `execDaemonWindowPssKb` | {'int': 3515} |
| `kind` | {'str': 3515} |
| `playwrightServerPssKb` | {'int': 3515} |
| `playwrightWorkerPssKb` | {'int': 3515} |
| `sandHostPssKb` | {'int': 3515} |
| `sessionSyncPssKb` | {'int': 3515} |
| `supervisorPssKb` | {'int': 3515} |
| `uaGovernorPssKb` | {'int': 3515} |
| `unrecognizedNodeProcesses` | {'int': 3515} |
| `unrecognizedNodePssKb` | {'int': 3515} |
| `webBotAuthPssKb` | {'int': 3515} |
| `windowRouterPssKb` | {'int': 3515} |
| `xfcePanelPssKb` | {'int': 3515} |
| `xvfbPssKb` | {'int': 3515} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 838} |
| `kind` | {'str': 838} |
| `source` | {'str': 838} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3515 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
