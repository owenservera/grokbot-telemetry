# sandbox_telemetry_parse — 2026-12-23 03:25:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8159693 lines=17705
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7959 |
| `process_role_sample` | 7959 |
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
| `chromeBrowserPssKb` | {'int': 7959} |
| `chromeGpuPssKb` | {'int': 7959} |
| `chromeOtherPssKb` | {'int': 7959} |
| `chromeProcesses` | {'int': 7959} |
| `chromeProfiles` | {'int': 7959} |
| `chromeRendererMaxPssKb` | {'int': 7959} |
| `chromeRendererPssKb` | {'int': 7959} |
| `chromeRenderers` | {'int': 7959} |
| `chromeTabs` | {'int': 7959} |
| `chromeTabsProbedProfiles` | {'int': 7959} |
| `chromeUtilityPssKb` | {'int': 7959} |
| `desktopPssKb` | {'int': 7959} |
| `hostPssKb` | {'int': 7959} |
| `kind` | {'str': 7959} |
| `memAvailableKb` | {'int': 7959} |
| `memTotalKb` | {'int': 7959} |
| `otherPssKb` | {'int': 7959} |
| `processes` | {'int': 7959} |
| `pssFallbackProcesses` | {'int': 7959} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7959} |
| `boundedLogPssKb` | {'int': 7959} |
| `boxNodeOtherPssKb` | {'int': 7959} |
| `cookiePersistPssKb` | {'int': 7959} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7959} |
| `execDaemonWindowProcesses` | {'int': 7959} |
| `execDaemonWindowPssKb` | {'int': 7959} |
| `kind` | {'str': 7959} |
| `playwrightServerPssKb` | {'int': 7959} |
| `playwrightWorkerPssKb` | {'int': 7959} |
| `sandHostPssKb` | {'int': 7959} |
| `sessionSyncPssKb` | {'int': 7959} |
| `supervisorPssKb` | {'int': 7959} |
| `uaGovernorPssKb` | {'int': 7959} |
| `unrecognizedNodeProcesses` | {'int': 7959} |
| `unrecognizedNodePssKb` | {'int': 7959} |
| `webBotAuthPssKb` | {'int': 7959} |
| `windowRouterPssKb` | {'int': 7959} |
| `xfcePanelPssKb` | {'int': 7959} |
| `xvfbPssKb` | {'int': 7959} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1775} |
| `kind` | {'str': 1775} |
| `source` | {'str': 1775} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7959 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
