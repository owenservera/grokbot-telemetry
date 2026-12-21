# sandbox_telemetry_parse — 2026-12-21 22:55:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6998387 lines=15172
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6829 |
| `process_role_sample` | 6829 |
| `store_fuse_start` | 1502 |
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
| `chromeBrowserPssKb` | {'int': 6829} |
| `chromeGpuPssKb` | {'int': 6829} |
| `chromeOtherPssKb` | {'int': 6829} |
| `chromeProcesses` | {'int': 6829} |
| `chromeProfiles` | {'int': 6829} |
| `chromeRendererMaxPssKb` | {'int': 6829} |
| `chromeRendererPssKb` | {'int': 6829} |
| `chromeRenderers` | {'int': 6829} |
| `chromeTabs` | {'int': 6829} |
| `chromeTabsProbedProfiles` | {'int': 6829} |
| `chromeUtilityPssKb` | {'int': 6829} |
| `desktopPssKb` | {'int': 6829} |
| `hostPssKb` | {'int': 6829} |
| `kind` | {'str': 6829} |
| `memAvailableKb` | {'int': 6829} |
| `memTotalKb` | {'int': 6829} |
| `otherPssKb` | {'int': 6829} |
| `processes` | {'int': 6829} |
| `pssFallbackProcesses` | {'int': 6829} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6829} |
| `boundedLogPssKb` | {'int': 6829} |
| `boxNodeOtherPssKb` | {'int': 6829} |
| `cookiePersistPssKb` | {'int': 6829} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6829} |
| `execDaemonWindowProcesses` | {'int': 6829} |
| `execDaemonWindowPssKb` | {'int': 6829} |
| `kind` | {'str': 6829} |
| `playwrightServerPssKb` | {'int': 6829} |
| `playwrightWorkerPssKb` | {'int': 6829} |
| `sandHostPssKb` | {'int': 6829} |
| `sessionSyncPssKb` | {'int': 6829} |
| `supervisorPssKb` | {'int': 6829} |
| `uaGovernorPssKb` | {'int': 6829} |
| `unrecognizedNodeProcesses` | {'int': 6829} |
| `unrecognizedNodePssKb` | {'int': 6829} |
| `webBotAuthPssKb` | {'int': 6829} |
| `windowRouterPssKb` | {'int': 6829} |
| `xfcePanelPssKb` | {'int': 6829} |
| `xvfbPssKb` | {'int': 6829} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1502} |
| `kind` | {'str': 1502} |
| `source` | {'str': 1502} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6829 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
