# sandbox_telemetry_parse — 2026-12-16 04:12:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3268888 lines=7155
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3187 |
| `process_role_sample` | 3187 |
| `store_fuse_start` | 771 |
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
| `chromeBrowserPssKb` | {'int': 3187} |
| `chromeGpuPssKb` | {'int': 3187} |
| `chromeOtherPssKb` | {'int': 3187} |
| `chromeProcesses` | {'int': 3187} |
| `chromeProfiles` | {'int': 3187} |
| `chromeRendererMaxPssKb` | {'int': 3187} |
| `chromeRendererPssKb` | {'int': 3187} |
| `chromeRenderers` | {'int': 3187} |
| `chromeTabs` | {'int': 3187} |
| `chromeTabsProbedProfiles` | {'int': 3187} |
| `chromeUtilityPssKb` | {'int': 3187} |
| `desktopPssKb` | {'int': 3187} |
| `hostPssKb` | {'int': 3187} |
| `kind` | {'str': 3187} |
| `memAvailableKb` | {'int': 3187} |
| `memTotalKb` | {'int': 3187} |
| `otherPssKb` | {'int': 3187} |
| `processes` | {'int': 3187} |
| `pssFallbackProcesses` | {'int': 3187} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3187} |
| `boundedLogPssKb` | {'int': 3187} |
| `boxNodeOtherPssKb` | {'int': 3187} |
| `cookiePersistPssKb` | {'int': 3187} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3187} |
| `execDaemonWindowProcesses` | {'int': 3187} |
| `execDaemonWindowPssKb` | {'int': 3187} |
| `kind` | {'str': 3187} |
| `playwrightServerPssKb` | {'int': 3187} |
| `playwrightWorkerPssKb` | {'int': 3187} |
| `sandHostPssKb` | {'int': 3187} |
| `sessionSyncPssKb` | {'int': 3187} |
| `supervisorPssKb` | {'int': 3187} |
| `uaGovernorPssKb` | {'int': 3187} |
| `unrecognizedNodeProcesses` | {'int': 3187} |
| `unrecognizedNodePssKb` | {'int': 3187} |
| `webBotAuthPssKb` | {'int': 3187} |
| `windowRouterPssKb` | {'int': 3187} |
| `xfcePanelPssKb` | {'int': 3187} |
| `xvfbPssKb` | {'int': 3187} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 771} |
| `kind` | {'str': 771} |
| `source` | {'str': 771} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3187 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
