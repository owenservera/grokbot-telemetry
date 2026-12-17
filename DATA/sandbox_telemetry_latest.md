# sandbox_telemetry_parse — 2026-12-17 02:17:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4266397 lines=9281
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4160 |
| `process_role_sample` | 4160 |
| `store_fuse_start` | 951 |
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
| `chromeBrowserPssKb` | {'int': 4160} |
| `chromeGpuPssKb` | {'int': 4160} |
| `chromeOtherPssKb` | {'int': 4160} |
| `chromeProcesses` | {'int': 4160} |
| `chromeProfiles` | {'int': 4160} |
| `chromeRendererMaxPssKb` | {'int': 4160} |
| `chromeRendererPssKb` | {'int': 4160} |
| `chromeRenderers` | {'int': 4160} |
| `chromeTabs` | {'int': 4160} |
| `chromeTabsProbedProfiles` | {'int': 4160} |
| `chromeUtilityPssKb` | {'int': 4160} |
| `desktopPssKb` | {'int': 4160} |
| `hostPssKb` | {'int': 4160} |
| `kind` | {'str': 4160} |
| `memAvailableKb` | {'int': 4160} |
| `memTotalKb` | {'int': 4160} |
| `otherPssKb` | {'int': 4160} |
| `processes` | {'int': 4160} |
| `pssFallbackProcesses` | {'int': 4160} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4160} |
| `boundedLogPssKb` | {'int': 4160} |
| `boxNodeOtherPssKb` | {'int': 4160} |
| `cookiePersistPssKb` | {'int': 4160} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4160} |
| `execDaemonWindowProcesses` | {'int': 4160} |
| `execDaemonWindowPssKb` | {'int': 4160} |
| `kind` | {'str': 4160} |
| `playwrightServerPssKb` | {'int': 4160} |
| `playwrightWorkerPssKb` | {'int': 4160} |
| `sandHostPssKb` | {'int': 4160} |
| `sessionSyncPssKb` | {'int': 4160} |
| `supervisorPssKb` | {'int': 4160} |
| `uaGovernorPssKb` | {'int': 4160} |
| `unrecognizedNodeProcesses` | {'int': 4160} |
| `unrecognizedNodePssKb` | {'int': 4160} |
| `webBotAuthPssKb` | {'int': 4160} |
| `windowRouterPssKb` | {'int': 4160} |
| `xfcePanelPssKb` | {'int': 4160} |
| `xvfbPssKb` | {'int': 4160} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 951} |
| `kind` | {'str': 951} |
| `source` | {'str': 951} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4160 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
