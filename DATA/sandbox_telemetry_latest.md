# sandbox_telemetry_parse — 2026-12-22 05:39:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7286782 lines=15800
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7111 |
| `process_role_sample` | 7111 |
| `store_fuse_start` | 1566 |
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
| `chromeBrowserPssKb` | {'int': 7111} |
| `chromeGpuPssKb` | {'int': 7111} |
| `chromeOtherPssKb` | {'int': 7111} |
| `chromeProcesses` | {'int': 7111} |
| `chromeProfiles` | {'int': 7111} |
| `chromeRendererMaxPssKb` | {'int': 7111} |
| `chromeRendererPssKb` | {'int': 7111} |
| `chromeRenderers` | {'int': 7111} |
| `chromeTabs` | {'int': 7111} |
| `chromeTabsProbedProfiles` | {'int': 7111} |
| `chromeUtilityPssKb` | {'int': 7111} |
| `desktopPssKb` | {'int': 7111} |
| `hostPssKb` | {'int': 7111} |
| `kind` | {'str': 7111} |
| `memAvailableKb` | {'int': 7111} |
| `memTotalKb` | {'int': 7111} |
| `otherPssKb` | {'int': 7111} |
| `processes` | {'int': 7111} |
| `pssFallbackProcesses` | {'int': 7111} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7111} |
| `boundedLogPssKb` | {'int': 7111} |
| `boxNodeOtherPssKb` | {'int': 7111} |
| `cookiePersistPssKb` | {'int': 7111} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7111} |
| `execDaemonWindowProcesses` | {'int': 7111} |
| `execDaemonWindowPssKb` | {'int': 7111} |
| `kind` | {'str': 7111} |
| `playwrightServerPssKb` | {'int': 7111} |
| `playwrightWorkerPssKb` | {'int': 7111} |
| `sandHostPssKb` | {'int': 7111} |
| `sessionSyncPssKb` | {'int': 7111} |
| `supervisorPssKb` | {'int': 7111} |
| `uaGovernorPssKb` | {'int': 7111} |
| `unrecognizedNodeProcesses` | {'int': 7111} |
| `unrecognizedNodePssKb` | {'int': 7111} |
| `webBotAuthPssKb` | {'int': 7111} |
| `windowRouterPssKb` | {'int': 7111} |
| `xfcePanelPssKb` | {'int': 7111} |
| `xvfbPssKb` | {'int': 7111} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1566} |
| `kind` | {'str': 1566} |
| `source` | {'str': 1566} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7111 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
