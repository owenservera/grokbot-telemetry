# sandbox_telemetry_parse — 2026-12-16 09:20:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3491815 lines=7635
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3404 |
| `process_role_sample` | 3404 |
| `store_fuse_start` | 817 |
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
| `chromeBrowserPssKb` | {'int': 3404} |
| `chromeGpuPssKb` | {'int': 3404} |
| `chromeOtherPssKb` | {'int': 3404} |
| `chromeProcesses` | {'int': 3404} |
| `chromeProfiles` | {'int': 3404} |
| `chromeRendererMaxPssKb` | {'int': 3404} |
| `chromeRendererPssKb` | {'int': 3404} |
| `chromeRenderers` | {'int': 3404} |
| `chromeTabs` | {'int': 3404} |
| `chromeTabsProbedProfiles` | {'int': 3404} |
| `chromeUtilityPssKb` | {'int': 3404} |
| `desktopPssKb` | {'int': 3404} |
| `hostPssKb` | {'int': 3404} |
| `kind` | {'str': 3404} |
| `memAvailableKb` | {'int': 3404} |
| `memTotalKb` | {'int': 3404} |
| `otherPssKb` | {'int': 3404} |
| `processes` | {'int': 3404} |
| `pssFallbackProcesses` | {'int': 3404} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3404} |
| `boundedLogPssKb` | {'int': 3404} |
| `boxNodeOtherPssKb` | {'int': 3404} |
| `cookiePersistPssKb` | {'int': 3404} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3404} |
| `execDaemonWindowProcesses` | {'int': 3404} |
| `execDaemonWindowPssKb` | {'int': 3404} |
| `kind` | {'str': 3404} |
| `playwrightServerPssKb` | {'int': 3404} |
| `playwrightWorkerPssKb` | {'int': 3404} |
| `sandHostPssKb` | {'int': 3404} |
| `sessionSyncPssKb` | {'int': 3404} |
| `supervisorPssKb` | {'int': 3404} |
| `uaGovernorPssKb` | {'int': 3404} |
| `unrecognizedNodeProcesses` | {'int': 3404} |
| `unrecognizedNodePssKb` | {'int': 3404} |
| `webBotAuthPssKb` | {'int': 3404} |
| `windowRouterPssKb` | {'int': 3404} |
| `xfcePanelPssKb` | {'int': 3404} |
| `xvfbPssKb` | {'int': 3404} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 817} |
| `kind` | {'str': 817} |
| `source` | {'str': 817} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3404 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
