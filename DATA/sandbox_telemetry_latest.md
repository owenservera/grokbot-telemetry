# sandbox_telemetry_parse — 2026-12-22 15:34:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7680933 lines=16661
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7494 |
| `process_role_sample` | 7494 |
| `store_fuse_start` | 1661 |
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
| `chromeBrowserPssKb` | {'int': 7494} |
| `chromeGpuPssKb` | {'int': 7494} |
| `chromeOtherPssKb` | {'int': 7494} |
| `chromeProcesses` | {'int': 7494} |
| `chromeProfiles` | {'int': 7494} |
| `chromeRendererMaxPssKb` | {'int': 7494} |
| `chromeRendererPssKb` | {'int': 7494} |
| `chromeRenderers` | {'int': 7494} |
| `chromeTabs` | {'int': 7494} |
| `chromeTabsProbedProfiles` | {'int': 7494} |
| `chromeUtilityPssKb` | {'int': 7494} |
| `desktopPssKb` | {'int': 7494} |
| `hostPssKb` | {'int': 7494} |
| `kind` | {'str': 7494} |
| `memAvailableKb` | {'int': 7494} |
| `memTotalKb` | {'int': 7494} |
| `otherPssKb` | {'int': 7494} |
| `processes` | {'int': 7494} |
| `pssFallbackProcesses` | {'int': 7494} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7494} |
| `boundedLogPssKb` | {'int': 7494} |
| `boxNodeOtherPssKb` | {'int': 7494} |
| `cookiePersistPssKb` | {'int': 7494} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7494} |
| `execDaemonWindowProcesses` | {'int': 7494} |
| `execDaemonWindowPssKb` | {'int': 7494} |
| `kind` | {'str': 7494} |
| `playwrightServerPssKb` | {'int': 7494} |
| `playwrightWorkerPssKb` | {'int': 7494} |
| `sandHostPssKb` | {'int': 7494} |
| `sessionSyncPssKb` | {'int': 7494} |
| `supervisorPssKb` | {'int': 7494} |
| `uaGovernorPssKb` | {'int': 7494} |
| `unrecognizedNodeProcesses` | {'int': 7494} |
| `unrecognizedNodePssKb` | {'int': 7494} |
| `webBotAuthPssKb` | {'int': 7494} |
| `windowRouterPssKb` | {'int': 7494} |
| `xfcePanelPssKb` | {'int': 7494} |
| `xvfbPssKb` | {'int': 7494} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1661} |
| `kind` | {'str': 1661} |
| `source` | {'str': 1661} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7494 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
