# sandbox_telemetry_parse — 2026-12-22 04:39:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7239995 lines=15701
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7065 |
| `process_role_sample` | 7065 |
| `store_fuse_start` | 1559 |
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
| `chromeBrowserPssKb` | {'int': 7065} |
| `chromeGpuPssKb` | {'int': 7065} |
| `chromeOtherPssKb` | {'int': 7065} |
| `chromeProcesses` | {'int': 7065} |
| `chromeProfiles` | {'int': 7065} |
| `chromeRendererMaxPssKb` | {'int': 7065} |
| `chromeRendererPssKb` | {'int': 7065} |
| `chromeRenderers` | {'int': 7065} |
| `chromeTabs` | {'int': 7065} |
| `chromeTabsProbedProfiles` | {'int': 7065} |
| `chromeUtilityPssKb` | {'int': 7065} |
| `desktopPssKb` | {'int': 7065} |
| `hostPssKb` | {'int': 7065} |
| `kind` | {'str': 7065} |
| `memAvailableKb` | {'int': 7065} |
| `memTotalKb` | {'int': 7065} |
| `otherPssKb` | {'int': 7065} |
| `processes` | {'int': 7065} |
| `pssFallbackProcesses` | {'int': 7065} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7065} |
| `boundedLogPssKb` | {'int': 7065} |
| `boxNodeOtherPssKb` | {'int': 7065} |
| `cookiePersistPssKb` | {'int': 7065} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7065} |
| `execDaemonWindowProcesses` | {'int': 7065} |
| `execDaemonWindowPssKb` | {'int': 7065} |
| `kind` | {'str': 7065} |
| `playwrightServerPssKb` | {'int': 7065} |
| `playwrightWorkerPssKb` | {'int': 7065} |
| `sandHostPssKb` | {'int': 7065} |
| `sessionSyncPssKb` | {'int': 7065} |
| `supervisorPssKb` | {'int': 7065} |
| `uaGovernorPssKb` | {'int': 7065} |
| `unrecognizedNodeProcesses` | {'int': 7065} |
| `unrecognizedNodePssKb` | {'int': 7065} |
| `webBotAuthPssKb` | {'int': 7065} |
| `windowRouterPssKb` | {'int': 7065} |
| `xfcePanelPssKb` | {'int': 7065} |
| `xvfbPssKb` | {'int': 7065} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1559} |
| `kind` | {'str': 1559} |
| `source` | {'str': 1559} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7065 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
