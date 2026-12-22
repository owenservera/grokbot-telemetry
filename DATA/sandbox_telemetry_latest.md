# sandbox_telemetry_parse — 2026-12-22 21:28:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7920762 lines=17183
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7727 |
| `process_role_sample` | 7727 |
| `store_fuse_start` | 1717 |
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
| `chromeBrowserPssKb` | {'int': 7727} |
| `chromeGpuPssKb` | {'int': 7727} |
| `chromeOtherPssKb` | {'int': 7727} |
| `chromeProcesses` | {'int': 7727} |
| `chromeProfiles` | {'int': 7727} |
| `chromeRendererMaxPssKb` | {'int': 7727} |
| `chromeRendererPssKb` | {'int': 7727} |
| `chromeRenderers` | {'int': 7727} |
| `chromeTabs` | {'int': 7727} |
| `chromeTabsProbedProfiles` | {'int': 7727} |
| `chromeUtilityPssKb` | {'int': 7727} |
| `desktopPssKb` | {'int': 7727} |
| `hostPssKb` | {'int': 7727} |
| `kind` | {'str': 7727} |
| `memAvailableKb` | {'int': 7727} |
| `memTotalKb` | {'int': 7727} |
| `otherPssKb` | {'int': 7727} |
| `processes` | {'int': 7727} |
| `pssFallbackProcesses` | {'int': 7727} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7727} |
| `boundedLogPssKb` | {'int': 7727} |
| `boxNodeOtherPssKb` | {'int': 7727} |
| `cookiePersistPssKb` | {'int': 7727} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7727} |
| `execDaemonWindowProcesses` | {'int': 7727} |
| `execDaemonWindowPssKb` | {'int': 7727} |
| `kind` | {'str': 7727} |
| `playwrightServerPssKb` | {'int': 7727} |
| `playwrightWorkerPssKb` | {'int': 7727} |
| `sandHostPssKb` | {'int': 7727} |
| `sessionSyncPssKb` | {'int': 7727} |
| `supervisorPssKb` | {'int': 7727} |
| `uaGovernorPssKb` | {'int': 7727} |
| `unrecognizedNodeProcesses` | {'int': 7727} |
| `unrecognizedNodePssKb` | {'int': 7727} |
| `webBotAuthPssKb` | {'int': 7727} |
| `windowRouterPssKb` | {'int': 7727} |
| `xfcePanelPssKb` | {'int': 7727} |
| `xvfbPssKb` | {'int': 7727} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1717} |
| `kind` | {'str': 1717} |
| `source` | {'str': 1717} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7727 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
