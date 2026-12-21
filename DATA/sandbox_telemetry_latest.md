# sandbox_telemetry_parse — 2026-12-21 23:19:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7014928 lines=15210
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6845 |
| `process_role_sample` | 6845 |
| `store_fuse_start` | 1508 |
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
| `chromeBrowserPssKb` | {'int': 6845} |
| `chromeGpuPssKb` | {'int': 6845} |
| `chromeOtherPssKb` | {'int': 6845} |
| `chromeProcesses` | {'int': 6845} |
| `chromeProfiles` | {'int': 6845} |
| `chromeRendererMaxPssKb` | {'int': 6845} |
| `chromeRendererPssKb` | {'int': 6845} |
| `chromeRenderers` | {'int': 6845} |
| `chromeTabs` | {'int': 6845} |
| `chromeTabsProbedProfiles` | {'int': 6845} |
| `chromeUtilityPssKb` | {'int': 6845} |
| `desktopPssKb` | {'int': 6845} |
| `hostPssKb` | {'int': 6845} |
| `kind` | {'str': 6845} |
| `memAvailableKb` | {'int': 6845} |
| `memTotalKb` | {'int': 6845} |
| `otherPssKb` | {'int': 6845} |
| `processes` | {'int': 6845} |
| `pssFallbackProcesses` | {'int': 6845} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6845} |
| `boundedLogPssKb` | {'int': 6845} |
| `boxNodeOtherPssKb` | {'int': 6845} |
| `cookiePersistPssKb` | {'int': 6845} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6845} |
| `execDaemonWindowProcesses` | {'int': 6845} |
| `execDaemonWindowPssKb` | {'int': 6845} |
| `kind` | {'str': 6845} |
| `playwrightServerPssKb` | {'int': 6845} |
| `playwrightWorkerPssKb` | {'int': 6845} |
| `sandHostPssKb` | {'int': 6845} |
| `sessionSyncPssKb` | {'int': 6845} |
| `supervisorPssKb` | {'int': 6845} |
| `uaGovernorPssKb` | {'int': 6845} |
| `unrecognizedNodeProcesses` | {'int': 6845} |
| `unrecognizedNodePssKb` | {'int': 6845} |
| `webBotAuthPssKb` | {'int': 6845} |
| `windowRouterPssKb` | {'int': 6845} |
| `xfcePanelPssKb` | {'int': 6845} |
| `xvfbPssKb` | {'int': 6845} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1508} |
| `kind` | {'str': 1508} |
| `source` | {'str': 1508} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6845 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
