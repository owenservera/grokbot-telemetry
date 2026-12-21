# sandbox_telemetry_parse — 2026-12-21 22:36:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6985087 lines=15143
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6816 |
| `process_role_sample` | 6816 |
| `store_fuse_start` | 1499 |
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
| `chromeBrowserPssKb` | {'int': 6816} |
| `chromeGpuPssKb` | {'int': 6816} |
| `chromeOtherPssKb` | {'int': 6816} |
| `chromeProcesses` | {'int': 6816} |
| `chromeProfiles` | {'int': 6816} |
| `chromeRendererMaxPssKb` | {'int': 6816} |
| `chromeRendererPssKb` | {'int': 6816} |
| `chromeRenderers` | {'int': 6816} |
| `chromeTabs` | {'int': 6816} |
| `chromeTabsProbedProfiles` | {'int': 6816} |
| `chromeUtilityPssKb` | {'int': 6816} |
| `desktopPssKb` | {'int': 6816} |
| `hostPssKb` | {'int': 6816} |
| `kind` | {'str': 6816} |
| `memAvailableKb` | {'int': 6816} |
| `memTotalKb` | {'int': 6816} |
| `otherPssKb` | {'int': 6816} |
| `processes` | {'int': 6816} |
| `pssFallbackProcesses` | {'int': 6816} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6816} |
| `boundedLogPssKb` | {'int': 6816} |
| `boxNodeOtherPssKb` | {'int': 6816} |
| `cookiePersistPssKb` | {'int': 6816} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6816} |
| `execDaemonWindowProcesses` | {'int': 6816} |
| `execDaemonWindowPssKb` | {'int': 6816} |
| `kind` | {'str': 6816} |
| `playwrightServerPssKb` | {'int': 6816} |
| `playwrightWorkerPssKb` | {'int': 6816} |
| `sandHostPssKb` | {'int': 6816} |
| `sessionSyncPssKb` | {'int': 6816} |
| `supervisorPssKb` | {'int': 6816} |
| `uaGovernorPssKb` | {'int': 6816} |
| `unrecognizedNodeProcesses` | {'int': 6816} |
| `unrecognizedNodePssKb` | {'int': 6816} |
| `webBotAuthPssKb` | {'int': 6816} |
| `windowRouterPssKb` | {'int': 6816} |
| `xfcePanelPssKb` | {'int': 6816} |
| `xvfbPssKb` | {'int': 6816} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1499} |
| `kind` | {'str': 1499} |
| `source` | {'str': 1499} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6816 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
