# sandbox_telemetry_parse — 2026-12-19 02:25:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6378392 lines=13839
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6222 |
| `process_role_sample` | 6222 |
| `store_fuse_start` | 1385 |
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
| `chromeBrowserPssKb` | {'int': 6222} |
| `chromeGpuPssKb` | {'int': 6222} |
| `chromeOtherPssKb` | {'int': 6222} |
| `chromeProcesses` | {'int': 6222} |
| `chromeProfiles` | {'int': 6222} |
| `chromeRendererMaxPssKb` | {'int': 6222} |
| `chromeRendererPssKb` | {'int': 6222} |
| `chromeRenderers` | {'int': 6222} |
| `chromeTabs` | {'int': 6222} |
| `chromeTabsProbedProfiles` | {'int': 6222} |
| `chromeUtilityPssKb` | {'int': 6222} |
| `desktopPssKb` | {'int': 6222} |
| `hostPssKb` | {'int': 6222} |
| `kind` | {'str': 6222} |
| `memAvailableKb` | {'int': 6222} |
| `memTotalKb` | {'int': 6222} |
| `otherPssKb` | {'int': 6222} |
| `processes` | {'int': 6222} |
| `pssFallbackProcesses` | {'int': 6222} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6222} |
| `boundedLogPssKb` | {'int': 6222} |
| `boxNodeOtherPssKb` | {'int': 6222} |
| `cookiePersistPssKb` | {'int': 6222} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6222} |
| `execDaemonWindowProcesses` | {'int': 6222} |
| `execDaemonWindowPssKb` | {'int': 6222} |
| `kind` | {'str': 6222} |
| `playwrightServerPssKb` | {'int': 6222} |
| `playwrightWorkerPssKb` | {'int': 6222} |
| `sandHostPssKb` | {'int': 6222} |
| `sessionSyncPssKb` | {'int': 6222} |
| `supervisorPssKb` | {'int': 6222} |
| `uaGovernorPssKb` | {'int': 6222} |
| `unrecognizedNodeProcesses` | {'int': 6222} |
| `unrecognizedNodePssKb` | {'int': 6222} |
| `webBotAuthPssKb` | {'int': 6222} |
| `windowRouterPssKb` | {'int': 6222} |
| `xfcePanelPssKb` | {'int': 6222} |
| `xvfbPssKb` | {'int': 6222} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1385} |
| `kind` | {'str': 1385} |
| `source` | {'str': 1385} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6222 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
