# sandbox_telemetry_parse — 2026-12-17 05:46:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4419693 lines=9614
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4309 |
| `process_role_sample` | 4309 |
| `store_fuse_start` | 986 |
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
| `chromeBrowserPssKb` | {'int': 4309} |
| `chromeGpuPssKb` | {'int': 4309} |
| `chromeOtherPssKb` | {'int': 4309} |
| `chromeProcesses` | {'int': 4309} |
| `chromeProfiles` | {'int': 4309} |
| `chromeRendererMaxPssKb` | {'int': 4309} |
| `chromeRendererPssKb` | {'int': 4309} |
| `chromeRenderers` | {'int': 4309} |
| `chromeTabs` | {'int': 4309} |
| `chromeTabsProbedProfiles` | {'int': 4309} |
| `chromeUtilityPssKb` | {'int': 4309} |
| `desktopPssKb` | {'int': 4309} |
| `hostPssKb` | {'int': 4309} |
| `kind` | {'str': 4309} |
| `memAvailableKb` | {'int': 4309} |
| `memTotalKb` | {'int': 4309} |
| `otherPssKb` | {'int': 4309} |
| `processes` | {'int': 4309} |
| `pssFallbackProcesses` | {'int': 4309} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4309} |
| `boundedLogPssKb` | {'int': 4309} |
| `boxNodeOtherPssKb` | {'int': 4309} |
| `cookiePersistPssKb` | {'int': 4309} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4309} |
| `execDaemonWindowProcesses` | {'int': 4309} |
| `execDaemonWindowPssKb` | {'int': 4309} |
| `kind` | {'str': 4309} |
| `playwrightServerPssKb` | {'int': 4309} |
| `playwrightWorkerPssKb` | {'int': 4309} |
| `sandHostPssKb` | {'int': 4309} |
| `sessionSyncPssKb` | {'int': 4309} |
| `supervisorPssKb` | {'int': 4309} |
| `uaGovernorPssKb` | {'int': 4309} |
| `unrecognizedNodeProcesses` | {'int': 4309} |
| `unrecognizedNodePssKb` | {'int': 4309} |
| `webBotAuthPssKb` | {'int': 4309} |
| `windowRouterPssKb` | {'int': 4309} |
| `xfcePanelPssKb` | {'int': 4309} |
| `xvfbPssKb` | {'int': 4309} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 986} |
| `kind` | {'str': 986} |
| `source` | {'str': 986} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4309 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
