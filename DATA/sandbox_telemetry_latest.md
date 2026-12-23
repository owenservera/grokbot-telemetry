# sandbox_telemetry_parse — 2026-12-23 03:35:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8169813 lines=17725
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7969 |
| `process_role_sample` | 7969 |
| `store_fuse_start` | 1775 |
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
| `chromeBrowserPssKb` | {'int': 7969} |
| `chromeGpuPssKb` | {'int': 7969} |
| `chromeOtherPssKb` | {'int': 7969} |
| `chromeProcesses` | {'int': 7969} |
| `chromeProfiles` | {'int': 7969} |
| `chromeRendererMaxPssKb` | {'int': 7969} |
| `chromeRendererPssKb` | {'int': 7969} |
| `chromeRenderers` | {'int': 7969} |
| `chromeTabs` | {'int': 7969} |
| `chromeTabsProbedProfiles` | {'int': 7969} |
| `chromeUtilityPssKb` | {'int': 7969} |
| `desktopPssKb` | {'int': 7969} |
| `hostPssKb` | {'int': 7969} |
| `kind` | {'str': 7969} |
| `memAvailableKb` | {'int': 7969} |
| `memTotalKb` | {'int': 7969} |
| `otherPssKb` | {'int': 7969} |
| `processes` | {'int': 7969} |
| `pssFallbackProcesses` | {'int': 7969} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7969} |
| `boundedLogPssKb` | {'int': 7969} |
| `boxNodeOtherPssKb` | {'int': 7969} |
| `cookiePersistPssKb` | {'int': 7969} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7969} |
| `execDaemonWindowProcesses` | {'int': 7969} |
| `execDaemonWindowPssKb` | {'int': 7969} |
| `kind` | {'str': 7969} |
| `playwrightServerPssKb` | {'int': 7969} |
| `playwrightWorkerPssKb` | {'int': 7969} |
| `sandHostPssKb` | {'int': 7969} |
| `sessionSyncPssKb` | {'int': 7969} |
| `supervisorPssKb` | {'int': 7969} |
| `uaGovernorPssKb` | {'int': 7969} |
| `unrecognizedNodeProcesses` | {'int': 7969} |
| `unrecognizedNodePssKb` | {'int': 7969} |
| `webBotAuthPssKb` | {'int': 7969} |
| `windowRouterPssKb` | {'int': 7969} |
| `xfcePanelPssKb` | {'int': 7969} |
| `xvfbPssKb` | {'int': 7969} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1775} |
| `kind` | {'str': 1775} |
| `source` | {'str': 1775} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7969 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
