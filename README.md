local MacLib = loadstring(game:HttpGet("https://github.com/biggaboy212/Maclib/releases/latest/download/maclib.txt"))()

local Window = MacLib:Window({
	Title = "Universal Armless Tool",
	Subtitle = "Copy by Kaltaris.",
	Size = UDim2.fromOffset(868, 650),
	DragStyle = 1,
	DisabledWindowControls = {},
	ShowUserInfo = true,
	Keybind = Enum.KeyCode.RightControl,
	AcrylicBlur = true,
})

local globalSettings = {
	UIBlurToggle = Window:GlobalSetting({
		Name = "Làm mờ giao diện người dùng",
		Default = Window:GetAcrylicBlurState(),
		Callback = function(bool)
			Window:SetAcrylicBlurState(bool)
			Window:Notify({
				Title = Window.Settings.Title,
				Description = (bool and "Bật" or "Tắt") .. " Làm mờ giao diện người dùng",
				Lifetime = 5
			})
		end,
	}),
	NotificationToggler = Window:GlobalSetting({
		Name = "Thông báo",
		Default = Window:GetNotificationsState(),
		Callback = function(bool)
			Window:SetNotificationsState(bool)
			Window:Notify({
				Title = Window.Settings.Title,
				Description = (bool and "Bật" or "Tắt") .. " Thông báo",
				Lifetime = 5
			})
		end,
	}),
	ShowUserInfo = Window:GlobalSetting({
		Name = "Hiển thị thông tin người dùng",
		Default = Window:GetUserInfoState(),
		Callback = function(bool)
			Window:SetUserInfoState(bool)
			Window:Notify({
				Title = Window.Settings.Title,
				Description = (bool and "Đang hiển thị" or "Đã che lại") .. " Hiển thị thông tin người dùng",
				Lifetime = 5
			})
		end,
	})
}

local tabGroups = {
	TabGroup1 = Window:TabGroup()
}

local tabs = {
	Esp = tabGroups.TabGroup1:Tab({ Name = "MainUsing", Image = "rbxassetid://84727577248856" }),
	Settings = tabGroups.TabGroup1:Tab({ Name = "Cài đặt", Image = "rbxassetid://75791170485208" })
}

local sections = {
	EspSection1 = tabs.Esp:Section({ Side = "Left" }),
	Esp2Section1 = tabs.Esp:Section({ Side = "Right" }),
  SettingsSection1 = tabs.Settings:Section({ Side = "Left" }),
}

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local HttpService = game:GetService("HttpService")
local RunService = game:GetService("RunService")

-- Config rieng cho Speed Tool va Jump Tool (khong phu thuoc MacLib)
local CONFIG_FILE = "arm_config.json"

local function LoadConfig()
    local data = { speedValue = 300, jumpValue = 50 }

    if type(isfile) == "function" and type(readfile) == "function" then
        local exists = false
        pcall(function()
            exists = isfile(CONFIG_FILE)
        end)

        if exists then
            local success, result = pcall(function()
                return HttpService:JSONDecode(readfile(CONFIG_FILE))
            end)

            if success and type(result) == "table" then
                data.speedValue = tonumber(result.speedValue) or data.speedValue
                data.jumpValue = tonumber(result.jumpValue) or data.jumpValue
            end
        end
    end
